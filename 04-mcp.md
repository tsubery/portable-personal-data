# MCP access and authorization

**Version:** 0.1-draft · **Status:** proposal · **Depends on:** [Storage](01-storage.md); [Projections](02-projections.md) for the projections tier only

## 1. Scope

An optional [MCP](https://modelcontextprotocol.io/specification/) server that gives AI clients scoped access, for example a fitness coach that reads the gym log and writes its own records. It uses storage and derived data directly and does not need [03](03-ingestion-api.md). The tools below are application-level, built on a maintained MCP SDK and an explicitly chosen protocol revision. Exporting AI conversations is not a goal.

A server implements one or more tiers:

| Tier | Provides | Needs |
|---|---|---|
| Documents (required) | Discovery, reading and writing raw documents | [01](01-storage.md) |
| Queries (optional) | Structured filters, aggregations and joins (§5) | A query engine of the implementer's choice |
| SQL (optional, requires queries) | Read-only SQL in a declared dialect (§5.2) | The isolation rules in §5.2 |
| Projections (optional) | Derived dataset discovery and refresh | [02](02-projections.md) |

A server lists only the tools of the tiers it implements. A documents-only server is conforming and is often enough: at the assumed scale, an agent can read the handful of documents it needs directly.

## 2. References

- Raw document: (`raw`, topic, filename). Its revision is its current digest.
- Derived dataset: (`derived`, topic), with its current `publication_id`.
- Raw JSON topics are also queryable as datasets (§5.1).

Never expose absolute paths, backend details or credentials. MCP resources, if offered, use server-issued URIs and the same authorization checks.

## 3. Authorization

This model is shared with [03](03-ingestion-api.md). Authenticate a principal, then check every call, including pagination, against grants of (namespace, topic, scope, operations). Default deny. Principals are the owner's tools and agents ([operating assumptions](01-storage.md#11-operating-assumptions)), not other people.

- `scope: exact` covers the topic only.
- `scope: subtree` covers the topic and its segment-delimited descendants: `fitness/activities` covers `fitness/activities/x` but not `fitness/activities-old`.

| Operation | Allows |
|---|---|
| `list` | Enumerating topics, documents, datasets |
| `describe` | Viewing schemas and metadata |
| `read` | Reading content |
| `create` | Adding a raw document |
| `update` | Replacing a record, with revision check |
| `delete` | Deleting a record, with revision check (records topics only) |
| `query` | Querying datasets and raw JSON topics |
| `refresh` | Triggering a processor |
| `publish` | Writing derived outputs (processors only) |
| `manage_topic` | Creating and configuring topics and schemas |

No operation implies another. A query requires `query` and `read` on every input. Discovery shows only permitted topics plus the minimal ancestors needed to reach them. Enforcement is in server code, never prompts. Policies and credentials are never exposed as documents.

```yaml
principal: fitness-coach
grants:
  - {namespace: raw, topic: fitness/activities, scope: subtree, allow: [list, describe, read]}
  - {namespace: raw, topic: fitness/check-ins, scope: exact, allow: [list, describe, read, query, create, update]}
  - {namespace: raw, topic: fitness/workouts, scope: exact, allow: [list, describe, read, query]}
  - {namespace: raw, topic: life/todo, scope: exact, allow: [list, describe, read, query, update]}
  - {namespace: derived, topic: fitness, scope: subtree, allow: [list, describe, read, query]}
```

### 3.1 Derived lineage

Derived read or query is allowed only if the principal can read every input topic, recursively. Unknown lineage is denied. A separate release policy may approve a reviewed, sanitized dataset without exposing its sources. Raw JSON topic queries need no lineage check.

## 4. Tools

| Tool | Tier | Arguments | Requires |
|---|---|---|---|
| `list_topics` | Documents | namespace, prefix?, cursor?, limit? | list |
| `describe_topic` | Documents | namespace, topic | describe |
| `list_documents` | Documents | namespace, topic, cursor?, limit? | list |
| `read_document` | Documents | namespace, topic, filename, range? | read |
| `create_document` | Documents | topic, filename?, content, content_type?, exact_name? | create |
| `update_document` | Documents | topic, filename, expected_revision, content | update |
| `delete_document` | Documents | topic, filename, expected_revision | delete |
| `configure_topic` | Documents | topic, mode?, schema?, expected_revision? | manage_topic |
| `query` | Queries | inputs, filters or sql, limit | query + read |
| `list_datasets` | Projections | namespace?, prefix?, cursor? | list |
| `describe_dataset` | Projections | namespace, topic | describe |
| `refresh_projection` | Projections | processor_id, output topic | refresh |

- Inputs are typed with JSON Schema; outputs are structured and bounded.
- **Create:** JSON `content` is a parsed value, normalized per [01 §3](01-storage.md#3-documents-and-json), and duplicate keys are rejected. Opaque content is sent as bounded base64; the server never fetches URLs. The result is `created` or `duplicate` with filename and revision, or `accepted` for create-only principals.
- **Update:** a full replacement in records topics only. `expected_revision` is required: an agent rereads before replacing, so the unconditional replace in [01 §5](01-storage.md#5-records) is not offered here. A stale revision is a conflict; the client rereads and retries.
- **Delete:** records topics only; keep it out of routine grants.
- **Configure topic:** follows [01 §2.3](01-storage.md#23-topic-configuration): creates or configures a topic, identical configuration is a no-op, and changing an existing one requires `expected_revision`. `describe_topic` returns the current revision. Lets an agent set up the record topics it writes to.
- Agents never write derived files. AI output goes to raw record topics. No admin, shell, raw file or database tools by default.

```json
{"topic": "fitness/check-ins", "filename": "2026-12-01.json", "exact_name": true,
 "content": {"date": "2026-12-01", "sleep_score": 67}}
```

## 5. Queries

The optional queries tier. The `query` tool runs over raw JSON topics (§5.1) and, with the projections tier, derived datasets. Joins are allowed when every input is authorized. Structured filters and aggregations are the minimum; SQL is a further optional tier (§5.2). The tool's input schema states whether it accepts `sql` and in which dialect. The query engine is the implementer's choice ([§5.3](#53-implementation-note-duckdb) describes one).

- Only authorized inputs are reachable. The server resolves inputs to files itself and accepts no paths or credentials from the client.
- CPU, memory, time, rows and bytes are bounded.
- Results carry columns and types, rows, a truncation flag, and the revisions or publication IDs read. Errors do not reveal unauthorized schema. Caches are scoped to the permission set.

### 5.1 Raw JSON topic queries

Lets an agent query JSON documents in any topic it can read, without a processor.

- A document holding a JSON object yields one row. A document holding a top-level array yields one row per element. Other top-level values yield one row with a single value column.
- Object members become columns. Columns come from the topic schema, or are inferred and flagged as inferred.
- Each row includes its document's filename and revision, plus the element index for array documents, under column names reported in the result. Updating a row means replacing its whole document with `update_document`.
- Non-JSON documents are excluded and counted.
- Requires `query` and `read` on the exact topic; child topics are never included.
- Documents are read per query or per session, which is acceptable at the assumed scale. There is no snapshot isolation against concurrent updates.

Joins across authorized topics and logical dedup work here too. Only opaque formats need a projection ([02](02-projections.md)).

### 5.2 SQL

SQL isolation (MUST):

- Expose only authorized tables.
- Disable file and network readers, extension loading, `ATTACH`, arbitrary pragmas and writes.
- Prevent client SQL from changing these settings.

Read-only connection modes are not isolation, and neither is filtering SQL text. If isolation is unavailable, offer structured queries only.

### 5.3 Implementation note: DuckDB

Non-normative. DuckDB is a convenient engine for the queries and SQL tiers, but nothing in this spec requires it.

1. Per principal (or per session), open an in-memory database and load only authorized inputs, from explicit file lists the server builds from the grants. `read_json` with `filename = true` matches the §5.1 row mapping, including one row per element of a top-level array; join revisions from the server's own digests.
2. Then lock the instance down before running client SQL:

   ```sql
   SET enable_external_access = false;   -- no file or URL access, ATTACH, COPY or extension loading
   SET autoinstall_known_extensions = false;
   SET autoload_known_extensions = false;
   SET memory_limit = '256MB';
   SET threads = 1;
   SET lock_configuration = true;        -- client SQL cannot revert the above
   ```

3. DuckDB has no statement timeout: interrupt the connection from the server after a deadline, and cap rows and bytes while fetching.
4. Rebuild the instance when grants or loaded topics change; at the assumed scale, rebuilding per session is simplest. Load a derived dataset only if the principal passes the lineage check (§3.1).
5. For stronger containment against engine bugs, run each instance in a separate process with OS limits and no network.

Setting names change between releases; check them against the DuckDB version in use.

## 6. Transport

- **Local:** stdio within the OS trust boundary.
- **Remote:** TLS and the authorization defined by the chosen MCP revision. Ingestion tokens and hook URLs are not assumed to work with MCP clients; map identities to the same grants. Never pass client tokens through to upstream services.
- **Hosted for several people:** one isolated instance per owner. The host sees plaintext.

## 7. Untrusted content

Returned documents are data, not instructions, and cannot grant permissions. Do not follow embedded URLs or execute content. Require human approval for destructive actions where the client supports it. Audit writes, denials and administrative changes without payloads.

## 8. Example: fitness coach

1. The coach reads the check-in schema and creates a validated record.
2. It queries recent check-ins, gym sessions from the gym log and todo items directly (§5.1), for example to confirm supplements were taken.
3. Processors combine fitness tracker and workout data into derived history, which the coach also queries.
4. To mark the day's gym workout done in the todo list, it rereads the item and calls `update_document` with the current revision. It cannot create or delete todo items.

Removing the MCP server leaves every record readable on disk.

## 9. Conformance

- The coach cannot list, read, update or query financial topics, including via joins or lineage.
- The coach can update `life/todo` items but cannot create or delete them, and cannot write `fitness/workouts`.
- An exact grant on `fitness/activities` excludes `fitness/activities/private` and `fitness/activities-old`.
- A create-only principal cannot learn whether content already existed.
- Repeated JSON creation yields one record.
- Updates and deletes in event topics, stale revisions and ungranted deletes are rejected.
- `configure_topic` without `manage_topic`, or with a stale revision, is rejected and changes nothing.
- A server offering only the documents tier conforms, and lists no query or projection tools.
- A raw query on `fitness/check-ins` returns only that topic's JSON documents with revisions.
- A raw query over a document holding an array returns one row per element, each with the document's filename and revision.
- If SQL is offered, it cannot read files, attach databases, load extensions or change its own settings.
- Discovery and pagination reveal only authorized data; revoked credentials fail.
- Instructions embedded in documents cannot expand permissions.

## 10. Open decisions

Tool names, tiers, policy format, resource URIs, pagination and structured query syntax are proposed. Prototype with one MCP client to validate its authentication and write support. The authorization model may move into its own spec.
