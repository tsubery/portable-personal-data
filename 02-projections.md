# Derived data and projections

**Version:** 0.1-draft · **Status:** proposal · **Depends on:** [Storage](01-storage.md)

## 1. Purpose

A processor turns authoritative documents into portable derived outputs that any consumer can read without adopting the processor's language or database. Derived data is disposable: it can be deleted and rebuilt from raw inputs and processor definitions. Anything that must survive a rebuild, such as user corrections or AI output, belongs in raw storage.

Projections are optional. Reading raw files directly, with DuckDB or any other tool, is encouraged whenever it is sufficient: joins and logical deduplication can be plain queries over raw topics, with no code to maintain or outputs to keep fresh. Add a processor only when direct reading falls short, typically to parse opaque formats such as PDF statements or binary activity files.

## 2. Outputs

- **Record batch:** rows of a named dataset as JSONL or a JSON array. Data, never SQL scripts.
- **Document:** JSON, Markdown, HTML, text or PDF.
- **Materialization:** DuckDB, SQLite or similar. Optional, rebuildable, never the interchange format.

Record batches MUST declare format and dataset, and SHOULD declare a schema: keys, types, nullability and, where relevant, units, decimal precision and timezone. There is no project-wide convention for the last three ([omissions](README.md#omissions)). Unknown values are never written as zero.

## 3. Layout

The derived root follows the naming rules of [01 §2.2](01-storage.md#22-names) as a separate namespace. Each output topic has exactly one owning processor and a reserved `_dataset.json` descriptor.

```text
Personal Data Derived/
  finance/brokerage/trades/
    _dataset.json
    trades.jsonl
```

```json
{
  "version": 1,
  "dataset": "finance/brokerage/trades",
  "kind": "records",
  "format": "jsonl",
  "processor": {"id": "brokerage.statements", "version": "1.0.0"},
  "publication_id": "run-2026-12-01-001",
  "mode": "snapshot",
  "files": ["trades.jsonl"],
  "key": ["account_id", "trade_id"],
  "provenance": "_meta/provenance.json"
}
```

Required fields: `version`, `dataset`, `kind` (`records` or `document`), `format`, `processor`, `publication_id`, `mode`, `files`. Optional: `key`, `schema`, `provenance`.

## 4. Processors

A processor is any executable, library, SQL transformation or service. A managed processor SHOULD declare:

```yaml
id: brokerage.statements
version: 1.0.0                # bump on any transformation change
inputs:
  - {namespace: raw, topic: finance/brokerage, recursive: true, pattern: "*.csv"}
outputs:
  - {namespace: derived, topic: finance/brokerage/trades, kind: records,
     format: jsonl, mode: snapshot, key: [account_id, trade_id]}
```

It also declares configuration and reference-data dependencies. Inputs may be derived datasets, but cycles are rejected. Processors need no write access to raw data. Untrusted processors run sandboxed.

## 5. Provenance

A publication MUST record the processor ID and version and its input revisions: path and digest for raw inputs, `publication_id` for derived ones. Record configuration and reference-data versions when needed to reproduce the result; never record tokens. Rebuilds should be equivalent, not necessarily byte-identical. AI output is not reproducible, so it is stored in raw, not published as derived data.

## 6. Snapshots and invalidation

Each publication is a complete snapshot of its dataset. At the assumed scale ([operating assumptions](01-storage.md#11-operating-assumptions)) a full rebuild is fine; incremental computation is an internal optimization.

- An input added, changed or removed, or a processor or configuration change, rebuilds affected outputs and removes stale rows.
- Caches must not mask changes; modification time alone is insufficient.
- On failure, keep the last good publication and mark it stale.
- Partitioned, upsert and tombstone modes are future work; snapshot consumers must not assume them.

### 6.1 Logical deduplication

Raw dedup is byte-level only, so overlapping statements and timestamped re-exports repeat domain records. Whatever reads them, a query or a processor, defines domain keys and a documented duplicate and correction policy. Conflicts are resolved deterministically or reported, never silently summed or dropped.

## 7. Publication

Stage, validate, then commit; readers see only committed files. For multi-file outputs, write an immutable generation and then atomically switch the descriptor. Keep old generations until readers finish. There is no cross-dataset atomicity. Direct directory readers should follow the descriptor.

## 8. Querying

DuckDB is a convenient consumer ([04 §5.3](04-mcp.md#53-implementation-note-duckdb)); any reader of the published files works. Derived data inherits its sources' access restrictions ([04 §3.1](04-mcp.md#31-derived-lineage)), and query endpoints follow [04 §5](04-mcp.md#5-queries). Raw topics can be queried without a projection ([04 §5.1](04-mcp.md#51-raw-json-topic-queries)), including joins and logical dedup. Projections are for opaque formats, or for a published, engine-neutral dataset that consumers share.

## 9. Conformance

| Case | Expected |
|---|---|
| Two statements contain the same trade | One trade, per documented key policy |
| Same processor, unchanged inputs, run twice | No duplicate rows |
| Source document removed | Its rows disappear after rebuild |
| Processor fails midway | Last publication remains, marked stale |
| Materialization or all derived data deleted | Rebuilt from published files or raw inputs |
| Two processors claim one output topic | Rejected |
| Unauthorized consumer queries a dataset | Denied, including indirect paths |

## 10. Open decisions

Descriptor fields, key declarations, provenance encoding and runner configuration are proposed. Incremental interchange and orchestration are deferred. Validate against brokerage parsing and fitness tracker/workout joins first.
