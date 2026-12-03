# HTTP ingestion API

**Version:** 0.1-draft · **Status:** proposal · **Depends on:** [Storage](01-storage.md), [authorization](04-mcp.md#3-authorization)

## 1. Scope

An optional HTTP service through which producers submit documents to raw topics, and set up the topics they write to, without holding storage credentials or using the backend's management console. It MUST implement [01](01-storage.md). It configures topics (§2), creates documents (§3) and optionally replaces records (§3.1): no document list, read or delete, and no derived writes. It is sized for the [operating assumptions](01-storage.md#11-operating-assumptions), not high throughput.

## 2. Topic configuration

A producer creates and configures its own topics per [01 §2.3](01-storage.md#23-topic-configuration), so adding an app needs no management interface:

```http
PUT /v1/topics/life/todo
Authorization: Bearer <token>
Content-Type: application/json

{"mode": "records",
 "schema": {"$schema": "https://json-schema.org/draft/2020-12/schema",
            "type": "object", "required": ["title", "done"]}}
```

- Requires `manage_topic` on the topic. A typical app token holds `create` and `manage_topic`, plus `update` if it replaces records (§3.1), on a subtree of its own, such as `life/todo`.
- The body is the whole configuration. Its revision is returned as `ETag`.
- New or unconfigured topic: `201 Created`. Same configuration: `200 OK` with `"status":"unchanged"`.
- Different configuration: requires `If-Match` with the current `ETag`; without it 409, stale 412.
- A `mode` change on a topic holding documents returns 409; an invalid schema returns 422.
- `GET /v1/topics/{topic}` returns the configuration and `ETag`; requires `describe`.

Topics cannot be deleted, and grants cannot be changed, through this API.

## 3. Document submission

```http
POST /v1/topics/fitness/check-ins
Authorization: Bearer <token>
Content-Type: application/json
Content-Disposition: attachment; filename="2026-12-01.json"

{"date":"2026-12-01","sleep_score":67}
```

- The body is one document, with no wrapper; binary uses `application/octet-stream` or its native type.
- The topic path is validated per [01 §2.2](01-storage.md#22-names). The grant must cover that exact topic, or a subtree containing it.
- `Content-Type` decides JSON handling per [01 §3](01-storage.md#3-documents-and-json).
- The `Content-Disposition` filename is optional and advisory.
- `Prefer: exact-filename` requires that name; different content at that path returns 409. A server honouring it MUST reply with `Preference-Applied: exact-filename` ([RFC 7240](https://www.rfc-editor.org/rfc/rfc7240.html)), and a client that requires it MUST check the reply.
- A `Content-Encoding` is decoded with bounded expansion before hashing.

### 3.1 Replacing a record (optional)

A server MAY offer this; one that doesn't returns 405, and producers that only add documents never need it. It implements the optional replace in [01 §5](01-storage.md#5-records), for an app that owns mutable records and syncs them, such as a todo list.

```http
PUT /v1/documents/life/todo/buy-milk.json
Authorization: Bearer <token>
Content-Type: application/json

{"title":"Buy milk","done":true}
```

- The last path segment is the filename; the rest is the topic. A separate `/v1/documents` prefix keeps this distinct from topic configuration.
- `records` topics only (409 otherwise). Requires `update`, plus `create` if the record is new.
- Without a precondition, it creates or replaces, and the last write wins. Use this only when the producer is the sole writer of these records.
- `If-Match` with a revision replaces only that revision; `If-None-Match: *` creates only. A failed precondition returns 412.
- `201 Created` for a new record; `200 OK` with `"status":"replaced"` or `"unchanged"` otherwise. The new revision is returned as `ETag`.
- Validation, atomic replacement and commit follow §4 and [01 §5](01-storage.md#5-records).

Not every producer that sends changing data needs this. An importer whose data grows during the day, such as a tracker export, can instead POST each full version to an `events` topic with a stable key and a version stamp, and readers keep the latest per key. That keeps history and needs only POST.

## 4. Processing

1. Authenticate; require `create` on the topic (`update` for a replace). A document submission never creates a topic; a misspelled topic is rejected rather than silently started. Producers create topics explicitly (§2).
2. Validate the path, media type, filename, size and rate.
3. Stage; normalize and validate JSON.
4. Deduplicate and commit per [01 §4](01-storage.md#4-deduplication).
5. Respond only after commit.

No idempotency key is needed: retrying the same content is safe. An optional request ID is for tracing only.

## 5. Responses

For a caller with `read` on the topic:

```http
HTTP/1.1 201 Created

{"status":"created","topic":"fitness/activities","path":"fitness/activities/activity-12345.gpx"}
```

A duplicate returns `200 OK` with `"status":"duplicate"` and the existing path.

For a create-only caller, both outcomes return `200 OK` with `{"status":"accepted"}` and no path or digest, so it cannot probe for existing content. Timing side channels remain. `exact-filename` is intended for callers with `read`.

| Status | Condition |
|---|---|
| 400 | Malformed path, filename or request |
| 401 | Missing, invalid, expired or revoked credential |
| 403 | Not permitted (may be returned as 404) |
| 405 | Replace not offered by this server |
| 409 | Exact-name conflict, digest collision, configuration conflict, or replace outside a `records` topic |
| 412 | Failed `If-Match` or `If-None-Match` precondition |
| 413 | Too large |
| 415 | Unsupported or inconsistent media type |
| 422 | Invalid JSON, schema violation or invalid schema |
| 429 | Rate limited (`Retry-After`) |
| 503 | Storage unavailable; nothing committed |

Error bodies use [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html) problem details, without internal paths or secrets. A rejection commits nothing; after a network failure, retry.

## 6. Authentication

Authentication identifies a principal; [04 §3](04-mcp.md#3-authorization) scopes it. Implement any subset of the methods below. Remote access requires TLS. Unauthenticated access is allowed only on loopback, with explicit opt-in.

| Method | Use |
|---|---|
| Bearer token | Scripts and importers; scope per topic, `create` only by default, plus `manage_topic` for apps that set up their own topics |
| HTTP Basic | Small private deployment |
| Session cookie | Browser UI; `Secure`, `HttpOnly`, `SameSite`, CSRF protection |
| OAuth/OIDC | Remote deployment; identifies the owner's clients, not other people |
| Hook URL | Webhooks that cannot set headers (§6.1) |

How credentials are issued is up to the server, for example a CLI command or an OAuth consent screen listing the topics and operations an app requests. Issuing one is the only step the owner takes when adding an app.

### 6.1 Hook URLs

`POST /v1/hooks/<token>`: a random token of at least 128 bits that resolves server-side to one principal, one topic (or configured subtree) and `create` only, with expiry and revocation. Store a verifier, not the token. Redact it from logs and traces. GET never ingests. Prefer header credentials where possible.

## 7. Security

- Limit size, decompression, concurrency and rate, sized for sparse producers.
- Never execute uploads, and never render them in a privileged origin.
- Document uploads cannot change configuration, schemas or permissions. Topic configuration requires `manage_topic` and never changes permissions.
- Audit principal, operation, topic and time; never bodies or secrets.
- Set CORS and CSRF policy explicitly for browser endpoints.
- When hosting for several people, run one isolated instance per owner.

## 8. Conformance

- Equivalent JSON or identical bytes in one topic yield one document; concurrent retries are safe.
- A `fitness/activities` create-only token cannot write `finance/brokerage`, read uploads, or create or configure topics.
- A document submitted to a topic that does not exist is rejected and creates nothing.
- Repeating the same topic configuration is a no-op.
- Changing an existing configuration without the current `ETag` is rejected and changes nothing.
- `mode` cannot change on a topic that holds documents.
- A server without replace returns 405 to `PUT /v1/documents/...` and changes nothing.
- A replace in an `events` topic, by a create-only token, or with a failed precondition is rejected and changes nothing.
- Replacing a record with identical content is a no-op.
- An exact grant does not cover descendants.
- Invalid input and revoked credentials commit nothing.
- A create-only response does not reveal whether content already existed.
- A storage failure is never reported as success.

## 9. Open decisions

Routes, response fields, whether replace stays optional, token formats, size limits and the supported authentication methods are proposed. Whether a configuration may reference shared schemas by URL, fetched once at configuration time, is open. An OpenAPI document can follow review.
