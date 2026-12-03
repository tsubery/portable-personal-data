# Authoritative storage

**Version:** 0.1-draft · **Status:** proposal · **Depends on:** [README](README.md)

## 1. Scope

Ordinary files organized by nested topics, holding acquired documents and structured records. A **managed writer** (library, HTTP service, MCP server) MUST:

- preserve non-JSON bytes;
- store JSON in stored form (§3);
- never create a second document for content already in the same topic (§4).

External writers can bypass these guarantees; existing directories stay usable.

### 1.1 Operating assumptions

All specifications in this set assume **one owner, sparse producers and small data**:

- One person owns all data. Principals are that person's tools, importers, processors and agents, not other people. Serving several people means one isolated instance per owner.
- A handful of producers submit occasionally; concurrent writes to one topic are rare.
- Total authoritative data is tens of MB, possibly low GB.

Consequences relied on throughout:

- Full scans, full snapshot rebuilds and in-process queries are acceptable. Catalogs and caches are optional optimizations.
- One managed writer per authoritative root. Coordination between independent writers is not specified.
- Revision preconditions are the only conflict mechanism.
- Storage backends are interchangeable; behaviour at scale is not addressed.

Multi-user, high-volume and multi-writer deployments are out of scope.

## 2. Layout

### 2.1 Roots and topics

Two disjoint, non-nested roots: `raw` (authoritative) and `derived` ([02](02-projections.md)). Names are logical. An optional state directory holds indexes, locks, caches and staging; it is never needed to read files and holds no secrets.

```text
Personal Data/            # raw root
  finance/brokerage/2026-11-statement.csv
  fitness/activities/activity-12345.gpx
  fitness/check-ins/
    _topic.json
    _schema.json
    2026-12-01.json
Personal Data Derived/    # derived root
Personal Data State/      # disposable
```

A **topic** is a directory path relative to its root (`fitness/activities`). Child directories are separate topics. A document is identified by namespace, topic and leaf filename. The root topic (`""`) is not writable by default.

### 2.2 Names

- Segments and filenames MUST NOT be empty, `.` or `..`, contain separators or control characters, or resolve outside the root.
- Names are case-sensitive. A backend that cannot distinguish case MUST reject colliding names, never alias them.
- URL segments are decoded once; encoded separators are rejected. Symlinks are not followed.
- Writers SHOULD keep supplied filenames where safe and avoid OS-reserved names and trailing dots or spaces.

Reserved in every topic: `_topic.json`, `_schema.json`, `_meta/`. They are not documents: excluded from dedup and listings, and never writable through document creation. A pre-existing directory using these names needs an alternative mapping before managed writes.

### 2.3 Topic configuration

Optional `_topic.json`:

```json
{"version": 1, "mode": "records", "schema": "_schema.json"}
```

- `mode`: `events` (default, append-only) or `records` (editable, §5).
- `schema`: local JSON Schema path; `_schema.json` is used if present. Dialect is 2020-12 unless `$schema` says otherwise.
- Settings are not inherited by child topics.

With an active schema, managed writers MUST validate every JSON create and update and reject invalid documents without writing. Do not insert defaults, coerce values or fetch remote `$ref`s. A schema does not restrict non-JSON documents. Readers SHOULD report invalid externally written files. Changing configuration requires `manage_topic` ([04 §3](04-mcp.md#3-authorization)) and never rewrites or revalidates existing documents.

Managed writers let producers create and configure their own topics ([03 §2](03-ingestion-api.md#2-topic-configuration), [04 §4](04-mcp.md#4-tools)), so adding an app needs no access to the backend:

- A configuration is the whole of `mode` (default `events`) and an optional inline JSON Schema. The writer stores `_topic.json` and `_schema.json` in stored form; omitting the schema removes it. Missing ancestor directories are created as unconfigured topics.
- Its revision is the digest of the identity form of `{"mode": ..., "schema": ...}`, with `mode` always present and `schema` omitted when there is none.
- A new or unconfigured topic (no `_topic.json` or `_schema.json`) is configured directly. Submitting the current configuration is a no-op, so producers can submit it on every run. Replacing a different configuration requires its current revision, so a second app adopting a topic cannot silently replace the first app's schema.
- The schema must be valid for its dialect, with no remote `$ref`s.
- `mode` cannot change once the topic holds documents.
- Topics are never deleted or renamed through managed writers, and configuring a topic never changes grants.

## 3. Documents and JSON

A document is one submitted file, with no wrapper added. A JSON array is one document.

A submission is JSON if its media type is `application/json` or `*/*+json`, or if no media type is given and the filename ends in `.json`. A `.json` filename with an explicit non-JSON media type MUST be rejected. Invalid JSON is rejected, not stored as bytes. All other formats are opaque.

JSON has two forms:

- **Identity form:** the [RFC 8785 (JCS)](https://www.rfc-editor.org/rfc/rfc8785.html) serialization in UTF-8. Used for hashing and comparison; never stored.
- **Stored form:** the identity form pretty-printed with two-space indent, one member or element per line, `": "` after keys, `{}`/`[]` for empty containers, one trailing LF and no BOM. Key order and scalar text are exactly as in the identity form. Produce it with a structure-aware formatter, not text substitution.

Reject duplicate keys and input invalid under JCS. Do not normalize Unicode. Use a tested JCS library; default sorted-key serializers differ in ordering and number format. JCS numbers are IEEE binary64, so encode exact decimals and large IDs as strings. A file whose whitespace was changed externally keeps its identity and revision.

| A | B | Result |
|---|---|---|
| `{"b":2,"a":1}` | `{ "a": 1, "b": 2 }` | Same |
| `{"x":1.0}` | `{"x":1}` | Same |
| `{"a":[1,2]}` | `{"a":[2,1]}` | Different |
| `{"x":"1"}` | `{"x":1}` | Different |
| `{"x":1,"x":2}` | | Reject |

Stored form example:

```json
{
  "date": "2026-12-01",
  "sleep_score": 67
}
```

## 4. Deduplication

Digest: SHA-256 over the identity form (JSON) or bytes (other), written `sha256:<lowercase hex>`. Content identity is `(raw, topic, digest)`. Filename, metadata, time, media type and caller are not part of it. Scope is the exact topic: not children, not other topics.

Create:

1. Require `create` on the exact topic.
2. Stage with a size limit; normalize and validate JSON.
3. Under a per-topic lock, search the topic's documents (including externally added ones) for the digest. Confirm a hit by comparing content; a mismatch is a collision error.
4. If present, return `duplicate` and change nothing, including metadata.
5. Otherwise write under the supplied name, or a unique variant if that name holds different content (timestamp plus suffix if none was supplied), and return `created`. Never overwrite.

Success means committed to the backend, not queued.

Identical resubmission is always safe. Re-export idempotence is not guaranteed: a source that embeds varying bytes produces new documents, which the importer avoids by tracking what it fetched, or a query or processor absorbs ([02 §6.1](02-projections.md#61-logical-deduplication)). Storage never alters opaque bytes.

Distinct observations with equal values must differ in content, e.g. by an `observed_at` field that stays stable across retries.

**Catalog.** Optional and rebuildable from files; never the source of identity. A stale catalog must not cause a missed duplicate. At the assumed scale it may be omitted. Scans may report external duplicates but MUST NOT delete or rewrite files.

## 5. Records

In `records` topics the filename is the record locator and its digest is the current revision. Embed a domain ID when references must survive renames.

- **Create:** as §4. With exact-name creation, a path holding different content is a conflict; identical content elsewhere in the topic is reported as `duplicate`, not copied.
- **Update:** requires `update`, an existing record and `expected_revision` equal to its current digest. Stale revision, or content identical to another record, is a conflict. Identical content is a no-op success. Replace atomically or fail.
- **Replace (optional):** a managed writer MAY also offer create-or-replace by filename without `expected_revision`, where the last write wins. It requires `update`, plus `create` if the record is new, and otherwise follows the update rules. It is meant for a producer that is the sole writer of its records; anything that edits records another producer also writes should use revisions.
- **Delete:** requires `delete` and the current revision.

Event topics have no managed update or delete. The owner may remove a mistaken upload directly on the backend; resubmission recreates it. Corrections are new events. History, soft delete and multi-record transactions are not provided.

## 6. Metadata

Optional per-document metadata in `_meta/`, keyed by a reversible encoding of the filename: source URL, original filename, source ID, first acquisition time, media type, tags. Not part of identity; duplicates keep first-write metadata. Never contains credentials. Documents remain readable without it.

## 7. Adapters

An adapter SHOULD support listing, reading, create-without-overwrite, conditional replace and delete, and change discovery. Any backend qualifies; the adapter maps its quirks (duplicate names in one cloud-drive folder, eventually consistent listings) onto this model and documents its durability and consistency. Staging files are invisible and cleaned up. Multi-writer coordination and scale are not required (§1.1).

## 8. Conformance

| Case | Expected |
|---|---|
| Same PDF twice, different names, one topic | One document; second returns `duplicate` |
| Same bytes in two topics | One document per topic |
| Equivalent JSON, reordered keys and spacing | One document, in stored form |
| Stored record re-indented externally, original resubmitted | Same revision; `duplicate` |
| Duplicate keys or schema violation | Reject; nothing written |
| Different bytes with an existing filename | New name; original unchanged |
| Concurrent identical submissions | At most one new document |
| Catalog deleted, same payload retried | `duplicate` |
| Record update with stale revision | Conflict; record unchanged |
| Update or delete in an event topic | Reject |
| Duplicates placed directly in folder | Reported; nothing deleted |
| Reserved name or traversal path | Reject |

## 9. Open decisions

SHA-256, exact-topic scope, reserved names, modes and stored-form layout are proposed. Filename portability, size limits and provenance format await adapter testing. Encryption at rest is to be decided ([omissions](README.md#omissions)).
