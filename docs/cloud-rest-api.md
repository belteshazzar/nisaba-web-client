# Nisaba Cloud REST API

The HTTP wire protocol for `Collection`/`Db` CRUD calls against
`https://api.nisaba.cloud`. This is the protocol the
`@belteshazzar/nisaba-web-client` driver speaks for you — it translates
`collection.find(...)` calls into the HTTP requests below and turns the
responses back into `ObjectId`/`Date`/cursor objects. Most applications
should use the driver; this reference is for anyone building their own
client or calling the API directly.

Change streams (`watch()`) are push-based and live on a separate
WebSocket channel — see [`cloud-websocket-api.md`](cloud-websocket-api.md).

## Contents

- [Authentication](#authentication)
- [Databases](#databases)
- [Wire format for documents](#wire-format-for-documents)
- [Endpoint reference](#endpoint-reference)
- [Cursor pagination protocol](#cursor-pagination-protocol)
- [Error format](#error-format)
- [Idempotency for writes](#idempotency-for-writes)
- [Limits](#limits)

## Authentication

Send your API key on every request:

```
Authorization: Bearer <api-key>
```

The API key identifies your account — an account id never appears in any
URL. There is nothing in a request path that could be edited to reach
another account's data; the only way to address an account is to hold its
key. Keys are created and revoked in the [console](https://nisaba.cloud/console/keys.html).

`GET /v1/ping` is an auth-only sanity check (`{ "ok": true }`) that
touches no database — useful for verifying a key at startup.

## Databases

One account can hold several **logical databases**, exactly like
MongoDB's `client.db(name)`. The database name appears explicitly in
every collection route (`/v1/db/{db}/collections/...`). If you only need
one database, use the name `default` — the driver does this when you
omit the name.

A database isn't provisioned ahead of time: like MongoDB, it springs
into existence the first time something is written to it. The same goes
for collections — referencing a collection name implicitly creates it,
so there is no 404 for "collection doesn't exist" anywhere in this API.
(How many databases your account can hold is a plan limit — see
[Limits](#limits).)

`GET /v1/databases` lists every database name the account has used
(`{ "databases": [...] }`).

## Wire format for documents

Plain JSON can't round-trip `ObjectId`/`Date`/binary values, so all
document payloads use MongoDB's own
[Extended JSON](https://www.mongodb.com/docs/manual/reference/mongodb-extended-json/)
convention (relaxed mode):

```json
{
  "_id":       { "$oid": "507f1f77bcf86cd799439011" },
  "name":      "Ada",
  "createdAt": { "$date": "2024-01-01T00:00:00.000Z" },
  "avatar":    { "$binary": { "base64": "Zm9v", "subType": "00" } }
}
```

One non-standard extension beyond Extended JSON: the `Pointer` type
serializes as `{ "$pointer": "<uint64 as decimal string>" }` — a string,
not a number, to avoid precision loss above 2^53.

The driver encodes and decodes this transparently; application code
using the driver only ever sees plain `ObjectId`/`Date`/`Uint8Array`
values.

## Endpoint reference

All bodies are Extended JSON. All responses `200` unless noted. `{db}`
is the logical database name; `{coll}` is the collection name (both
URL-encoded; `/` and NUL are illegal in names).

| Method & path | Body | Response | Driver method |
|---|---|---|---|
| `GET /v1/ping` | — | `{ ok: true }` | `NisabaClient.connect()` |
| `GET /v1/databases` | — | `{ databases[] }` | `NisabaClient.listDatabases()` |
| `POST /v1/db/{db}/collections/{coll}/insert-one` | `{ document }` | `{ insertedId }` | `insertOne` |
| `POST /v1/db/{db}/collections/{coll}/insert-many` | `{ documents[], ordered? }` | `{ insertedIds[] }` | `insertMany` |
| `POST /v1/db/{db}/collections/{coll}/find-one` | `{ filter?, projection? }` | `{ document \| null }` | `findOne` |
| `POST /v1/db/{db}/collections/{coll}/find` | `{ filter?, projection?, sort?, skip?, limit?, batchSize? }` | `{ batch[], cursorId \| null }` | `find` (see [cursor protocol](#cursor-pagination-protocol)) |
| `GET /v1/cursors/{cursorId}/next?batchSize=N` | — | `{ batch[], cursorId \| null }` | cursor continuation |
| `DELETE /v1/cursors/{cursorId}` | — | `204` | close cursor early |
| `POST /v1/db/{db}/collections/{coll}/update-one` | `{ filter, update, upsert? }` | `{ matchedCount, modifiedCount, upsertedId? }` | `updateOne` |
| `POST /v1/db/{db}/collections/{coll}/update-many` | `{ filter, update, upsert? }` | `{ matchedCount, modifiedCount }` | `updateMany` |
| `POST /v1/db/{db}/collections/{coll}/replace-one` | `{ filter, replacement, upsert? }` | `{ matchedCount, modifiedCount, upsertedId? }` | `replaceOne` |
| `POST /v1/db/{db}/collections/{coll}/find-one-and-update` | `{ filter, update, upsert?, returnDocument? }` | `{ value }` | `findOneAndUpdate` |
| `POST /v1/db/{db}/collections/{coll}/find-one-and-replace` | `{ filter, replacement, upsert?, returnDocument? }` | `{ value }` | `findOneAndReplace` |
| `POST /v1/db/{db}/collections/{coll}/find-one-and-delete` | `{ filter? }` | `{ value }` | `findOneAndDelete` |
| `POST /v1/db/{db}/collections/{coll}/delete-one` | `{ filter? }` | `{ deletedCount }` | `deleteOne` |
| `POST /v1/db/{db}/collections/{coll}/delete-many` | `{ filter? }` | `{ deletedCount }` | `deleteMany` |
| `POST /v1/db/{db}/collections/{coll}/count-documents` | `{ filter? }` | `{ count }` | `countDocuments` |
| `GET /v1/db/{db}/collections/{coll}/estimated-count` | — | `{ count }` | `estimatedDocumentCount` |
| `POST /v1/db/{db}/collections/{coll}/distinct` | `{ field, filter? }` | `{ values[] }` | `distinct` |
| `POST /v1/db/{db}/collections/{coll}/bulk-write` | `{ operations[] }` | `{ insertedCount, matchedCount, modifiedCount, deletedCount, upsertedIds[] }` | `bulkWrite` |
| `POST /v1/db/{db}/collections/{coll}/indexes` | `{ keys, options? }` | `{ name }` | `createIndex` |
| `GET /v1/db/{db}/collections/{coll}/indexes` | — | `{ indexes[] }` | `listIndexes` |
| `DELETE /v1/db/{db}/collections/{coll}/indexes/{name}` | — | `204` | `dropIndex` |
| `GET /v1/db/{db}/collections` | — | `{ collections[] }` | `listCollections` |
| `DELETE /v1/db/{db}/collections/{coll}` | — | `204` | `dropCollection` |

Cursor routes (`/v1/cursors/{cursorId}/...`) don't carry `{db}` — a
cursor id already identifies the query it was opened against.

**Why `POST` for `find`/`findOne`, not `GET` + query string:** filters
are arbitrarily nested objects with Extended-JSON-typed leaves
(`ObjectId`/`Date`/regex) — they don't fit cleanly in a query string.
Same reason Elasticsearch's `_search` and DynamoDB's `Query` are
POST-with-body APIs.

Not supported (and not silently ignored — requests using them are
rejected): the MongoDB aggregation pipeline and multi-document
transactions.

## Cursor pagination protocol

A `find` whose results don't fit one batch returns a `cursorId` to page
through the rest:

```
Client                                  Server
  │  POST /v1/db/app/collections/users/find
  │  { filter: {...}, batchSize: 100 }   │
  ├──────────────────────────────────────>
  │  200 { batch: [100 docs],            │
  │        cursorId: "w3.lz9k.a1b2" }    │
  <──────────────────────────────────────┤
  │  GET /v1/cursors/w3.lz9k.a1b2/next   │
  ├──────────────────────────────────────>
  │  200 { batch: [100 docs],            │
  │        cursorId: "w3.lz9k.a1b2" }    │
  <──────────────────────────────────────┤
  │            ... repeat ...            │
  │  GET /v1/cursors/w3.lz9k.a1b2/next   │
  ├──────────────────────────────────────>
  │  200 { batch: [37 docs],             │
  │        cursorId: null }  ← exhausted │
  <──────────────────────────────────────┤
```

- **`cursorId` is opaque** — its format is internal and may change; never
  parse or construct one.
- **`cursorId: null` in a response** means "no more data" — the server
  has already closed the cursor, no follow-up call needed. This also
  covers the common case where the whole result fits in the first batch.
- **Lifecycle**: a cursor idle for 60 seconds (no `/next` call) expires
  automatically. `DELETE /v1/cursors/{id}` closes one early — do this
  when abandoning iteration, mirroring the driver's `cursor.close()`.
- **Cursors can be invalidated early** by server-side maintenance or
  rebalancing. A `/next` on a dead cursor returns `404` with code
  `CursorNotFound` (the driver throws `NisabaCursorNotFoundError`, the
  same failure mode as MongoDB's `MongoCursorNotFoundError`). Handle it
  by re-running the query.
- **`batchSize`**: default 100, server-enforced maximum 1000 (you can ask
  for less, never more).

## Error format

```json
{
  "error": {
    "code": 11000,
    "codeName": "DuplicateKey",
    "message": "E11000 duplicate key error, index: email_1"
  }
}
```

Where a failure maps onto a real MongoDB error, the response reuses
Mongo's published code/codeName (`11000`/`DuplicateKey`,
`43`/`CursorNotFound`, ...) so error-handling code written against a
MongoDB driver (`err.code === 11000`) works unchanged. The HTTP status
carries the broad category; the body carries the specific error:

| HTTP status | Meaning |
|---|---|
| `400` | Malformed body / invalid filter or update shape / unsupported operator |
| `401` | Missing or invalid API key |
| `403` | Plan limit: code `storage-limit-exceeded` (writes while over the storage cap — reads keep working, data is never deleted) or `database-limit-exceeded` (the request would create a database beyond the plan's count) |
| `404` | Cursor not found or expired |
| `409` | Write conflict (duplicate key on a unique index) |
| `429` | Rate limited, or code `daily-limit-exceeded` — past the plan's daily read/write allowance. Both include `Retry-After`; the daily one points at midnight UTC |
| `503` | Temporarily unavailable — transient server-side condition. Includes `Retry-After`; retry with backoff (the driver retries these automatically, like MongoDB's `retryWrites`/`retryReads`) |
| `500` | Internal error |

## Idempotency for writes

Any write endpoint (`insert-*`, `update-*`, `replace-one`, `delete-*`,
`bulk-write`, `find-one-and-*`) accepts an optional `Idempotency-Key`
header. The server remembers each `(account, key) → response` pair for
10 minutes; retrying a request with the same key returns the recorded
response instead of reapplying the write. A client that times out
waiting for a response can therefore retry safely without risking a
double-insert.

## Limits

Storage, database count, daily read/write allowances, and change-stream
availability depend on your plan — see
[nisaba.cloud/pricing](https://nisaba.cloud/pricing.html). Exceeding
them produces the `403`/`429` responses in the table above; request
bursts are additionally rate-limited per account (`429` with
`Retry-After`).
