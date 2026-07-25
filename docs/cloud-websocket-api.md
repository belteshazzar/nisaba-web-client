# Nisaba Cloud WebSocket API: change stream subscriptions

Companion to [`cloud-rest-api.md`](cloud-rest-api.md), covering the one
piece deliberately left out of it: `watch()`. One WebSocket connection
per client, multiplexing every subscription that client holds across
every collection it watches. Everything CRUD stays on the REST API —
this channel never carries a `find`/`insertOne`/etc. call.

The `@belteshazzar/nisaba-web-client` driver implements this protocol
(including reconnection) behind the same `.on('change')`/`for await`
surface as a MongoDB change stream; this reference is for anyone
building their own client.

## Contents

- [Connection & auth](#connection--auth)
- [Message envelope](#message-envelope)
- [Subscribing / unsubscribing](#subscribing--unsubscribing)
- [Change event delivery](#change-event-delivery)
- [No resume: a deliberate scope limit](#no-resume-a-deliberate-scope-limit)
- [Backpressure & slow consumers](#backpressure--slow-consumers)
- [Heartbeat & idle timeout](#heartbeat--idle-timeout)
- [Close codes](#close-codes)
- [Reconnection is the client's job](#reconnection-is-the-clients-job)

## Connection & auth

Connect to `wss://api.nisaba.cloud/v1/stream`. Browser `WebSocket` can't
set an `Authorization` header, so auth is the first message instead:

```json
→ { "type": "auth", "apiKey": "sk_live_..." }
← { "type": "authAck" }
```

Any other message sent before `authAck`, or no `auth` message within 5
seconds of connecting, closes the socket (`4401`, see
[close codes](#close-codes)). Once authenticated, the connection is
pinned to your account for its lifetime — same "the key is the identity"
rule as the REST API.

## Message envelope

Every message is one JSON object, `{ "type": ..., ... }`. Document
payloads inside `event.documentKey`/`event.fullDocument` use the same
[Extended JSON](cloud-rest-api.md#wire-format-for-documents) convention
as the REST API — one wire format for documents across both channels.

| Direction | `type` | Purpose |
|---|---|---|
| → | `auth` | First message, API key |
| ← | `authAck` / `authError` | Auth result |
| → | `subscribe` | Start watching a collection |
| ← | `subscribed` / `subscribeError` | Subscription result |
| → | `unsubscribe` | Stop watching |
| ← | `unsubscribed` | Ack |
| ← | `change` | A change event push |
| → | `ping` / ← `pong` | Liveness (either side may initiate) |
| ← | `error` | Connection-level error (see [close codes](#close-codes)) |

## Subscribing / unsubscribing

```json
→ { "type": "subscribe", "requestId": "r1", "db": "app", "collection": "users", "pipeline": [] }
← { "type": "subscribed", "requestId": "r1", "subscriptionId": "sub_9f2a" }
```

`requestId` is client-chosen and used only to correlate the ack;
`subscriptionId` is server-issued and is what every subsequent `change`
message tags. `db` selects the logical database the collection lives in
(see the REST API's [Databases](cloud-rest-api.md#databases) section)
and defaults to `"default"` if omitted. One connection can hold many
concurrent subscriptions — multiple collections, multiple databases, or
the same collection more than once with different local handlers.

`pipeline` exists for shape-compatibility with MongoDB's
`watch(pipeline, options)` signature, but aggregation-pipeline filtering
is not supported: the server rejects anything non-empty with a
`subscribeError`.

```json
→ { "type": "unsubscribe", "subscriptionId": "sub_9f2a" }
← { "type": "unsubscribed", "subscriptionId": "sub_9f2a" }
```

Unsubscribing is local to the connection — it never closes the socket.

Subscription-level problems (bad collection name, non-empty `pipeline`,
the per-account subscription-count cap, or a plan without change
streams — `error.code: "plan-limit"`) come back as `subscribeError`
messages, not connection closes: one rejected `subscribe` doesn't take
down the other subscriptions multiplexed on the same socket.

## Change event delivery

```json
← {
    "type": "change",
    "subscriptionId": "sub_9f2a",
    "event": {
      "operationType": "update",
      "ns": { "coll": "users" },
      "documentKey": { "_id": { "$oid": "507f1f77bcf86cd799439011" } },
      "fullDocument": { "_id": { "$oid": "..." }, "name": "Ada", "team": "kernel" }
    }
  }
```

`operationType` ∈ `insert | update | replace | delete`; `fullDocument`
is absent for `delete`. Delivery is ordered and reliable *within one
connection* (WebSocket rides on TCP) — no dedup or sequence numbers are
needed while connected. The only gap is across a disconnect, covered
next.

## No resume: a deliberate scope limit

Change events are generated live, at write time — there is no durable
event log server-side, so **this protocol offers no resume tokens or
replay**. A dropped connection loses whatever changes happened during
the gap; reconnecting starts a fresh subscription from "now," not from
where it left off.

If a write must never be silently missed, `watch()` isn't sufficient
alone — pair it with a periodic reconciling read (e.g.
`find({ updatedAt: { $gte: lastSeenTimestamp } })`), the same way
MongoDB change-stream users are advised to handle resume-token expiry.
The failure mode here is just a zero-length resume window instead of a
multi-hour one — not a new category of problem.

## Backpressure & slow consumers

A subscriber that reads slower than its data changes would otherwise
accumulate an unbounded outbound queue. Each connection's pending-event
queue is capped (1000 events or 4 MB, whichever comes first); on
overflow the connection is closed (`4413`) rather than buffering without
limit or silently dropping individual events — an explicit "you fell
behind, reconnect" is easier to reason about than a gap you can't
detect.

## Heartbeat & idle timeout

The server sends `{ "type": "ping" }` every 30 seconds; reply
`{ "type": "pong" }` within 10 seconds or the connection is closed
(`1001`). This also keeps intermediary proxies (which commonly drop
WebSocket connections after ~60 s without frames) from severing healthy
connections.

## Close codes

| Code | Meaning | Client should |
|---|---|---|
| `1000` | Normal closure (client-initiated) | — |
| `1001` | Going away (idle timeout, or server deploy/restart) | Reconnect with backoff |
| `4401` | Auth missing, invalid, or expired | Refresh credentials, don't blind-retry |
| `4409` | Server-side maintenance moved a database this connection was subscribed to | Reconnect, resubscribe |
| `4413` | Slow consumer, queue overflowed | Reconnect; consider narrower subscriptions |
| `4429` | Too many concurrent *connections* for this account | Back off, don't open more connections |

`4409` needs no special handling beyond what any disconnect already
requires: because there is no resume (above), "reconnect and resubscribe
from now" is the response to every close code except `4401`.

## Reconnection is the client's job

The server keeps no memory of what a disconnected client was subscribed
to — resubscription is entirely on the client. Track your own "currently
watching" set locally and, on reconnect: `auth` → re-issue `subscribe`
for each collection → resume dispatching to the handlers your
application already holds. Use exponential backoff with jitter, capped
(e.g. 30 s), same as any long-lived-connection client. The
`@belteshazzar/nisaba-web-client` driver does all of this for you.
