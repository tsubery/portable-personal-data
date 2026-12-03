# Portable Personal Data

**The Unix philosophy for personal data:** small tools that each do one thing, working together through plain files you own.

A small set of specifications that let independent people build the pieces of personal-data software (importers, storage, processors, dashboards, AI assistants) and have those pieces work together. They share files and a few small protocols instead of each building a whole private stack.

**Version:** 0.1-draft · **Status:** proposal, not yet implemented

## The problem: one vertical stack per app

Every personal-data project ends up building its own complete stack. The stacks below are illustrative composites, not descriptions of particular products, and real apps vary in which layers they have:

```text
 Portfolio tracker   Budgeting app       Fitness coach       Gym log             Todo app
 ┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
 │ UI           │    │ UI           │    │ UI / chat    │    │ UI           │    │ UI           │
 │ AI prompts   │    │ rules        │    │ AI vendor    │    │ routines     │    │ reminders    │
 │ queries      │    │ queries      │    │ queries      │    │ queries      │    │ queries      │
 │ app database │    │ app database │    │ notes app DB │    │ app database │    │ app database │
 │ dedup, auth  │    │ dedup, auth  │    │ auth         │    │ sync, auth   │    │ sync, auth   │
 │ importer     │    │ importer     │    │ tracker sync │    │ manual entry │    │ import       │
 └──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘
```

The portfolio tracker and the budgeting app both import the same bank statements, each with its own parser, deduplication and database. The fitness coach never sees the sets and weights recorded in the gym log, though both are about the same training, and can't tick off the workout on your todo list.

This causes recurring problems:

- **Data is captive.** The only durable copy of your history sits in one app's database and schema. Keeping it means keeping an account, a subscription or a self-hosted server alive for every app. Porting or backing it up means a different export process per app, if one exists. When the app is abandoned or the subscription lapses, the data is stranded.
- **AI access is owned by the platform.** Where an app offers AI features at all, it is usually the vendor's own built-in assistant. Few apps provide an MCP server, and those that do expose only the operations the vendor chooses, tied to its account and plan. An assistant can connect to several such servers, but each one is a separate gateway with its own account, authentication, tool vocabulary and limits, and the data never leaves the vendor. The prompts, workflows and automations you build around one app's AI access stop working when you leave the app, so the AI layer becomes one more reason to stay.
- **Originals are discarded.** Importers keep parsed rows and drop the source statement or activity file, so a parser bug can't be fixed retroactively.
- **Every layer is coupled to the rest of its stack.** Ingestion, deduplication, storage, authentication and backup are rebuilt for each app, with each copy's bugs maintained separately, so most upkeep goes to plumbing rather than the feature that makes the app useful. To improve one parser, a contributor first has to learn and run the whole stack, and replacing one layer, such as the UI, database or AI provider, means migrating the data.
- **Domains can't see each other.** A fitness coach often can't use your gym log, sleep log or todo list.

AI code generation makes these stacks cheap to produce. That multiplies them, making the problem worse without making them work together.

## The idea: horizontal layers with shared contracts

Cut the stacks horizontally and specify only the seams between the layers:

```text
 importers / AI agents / apps                 (anyone's, replaceable)
 ───────── submit: plain files, HTTP (03), MCP (04) ─────────
 raw: original files and JSON records, by topic (01)
 ───────── read files, publish record batches (02) ──────────
 derived, optional: tables and documents (02)
 ───────── read files, scoped queries (04) ──────────────────
 dashboards / SQL / search / AI clients       (anyone's, replaceable)
```

| Concern | Vertical stack | This proposal |
|---|---|---|
| Source of truth | App database | Ordinary files in storage you choose |
| Accounts and hosting | One account, subscription or server per app | One archive in storage you already have |
| Backup and porting | A different export per app | Copy a single folder with existing backup or sync tools |
| Original documents | Often discarded | Kept byte-for-byte for archive or reprocessing |
| Importer reliability | Per-importer checkpoints | Stateless; resubmitting identical content is a no-op |
| Deduplication | Reimplemented per app | Byte-level in storage, domain-level in queries or processors |
| Maintenance | Every project maintains its own plumbing | Plumbing is shared; projects maintain their own unique logic |
| Cost to contribute | Learn and run the whole stack | Implement or improve one component against one contract |
| Changing UI, DB or AI vendor | Data migration | Point the new component at the same topic, which is just a folder |
| Cross-domain use | Manual exports | One archive, scoped grants |
| AI access | Per vendor, on the vendor's terms, if offered at all | One MCP interface over all your data, scoped by your own grants |
| AI memory | Chat transcripts | Structured records you own |
| Access control | Typically whole database or nothing | Per topic and operation |
| The software disappears | Data stranded | Files still open in ordinary tools |

## Build one piece, compose with everyone else's

The main goal is that contributors don't have to care about anyone else's stack. Each kind of contribution depends only on a contract, never on another implementation:

| You build | You depend on | Anyone can then |
|---|---|---|
| An importer for a bank, tracker or app | Writing files to a topic, or one HTTP POST | Process, query or display that data |
| A storage adapter (local filesystem, Google Drive, OneDrive, S3-compatible bucket) | [01-storage](01-storage.md) | Run every importer and processor on that backend |
| A query (monthly spending, training load) | Reading raw topics or published datasets | Reuse it in any notebook, dashboard or agent |
| A processor (PDF statement parser, activity file decoder) | Reading raw files and publishing batches ([02](02-projections.md)) | Query or chart the output with any tool |
| A dashboard, CLI or notebook | Reading raw topics or published JSON and JSONL | Use it with any importer's data |
| An AI assistant integration | The MCP tools and grants ([04](04-mcp.md)) | Swap assistants without losing what was recorded |
| A topic schema (e.g. a todo item) | JSON Schema in `_schema.json` | Interoperate across apps that adopt it |

Three people who have never talked can write a bank-statement importer, a statement parser and a spending dashboard, and those pieces work together. If one of them stops maintaining their piece, the others keep working and the data stays on disk.

There is no universal schema. Shared schemas emerge per domain where people find them useful: a common todo-item schema lets any todo UI, calendar view and AI planner read and write the same records.

## Example applications

The applications below illustrate what could be built on these contracts. They are not features of the framework, which knows nothing about any domain. Topics are ordinary directories that each owner names and organizes as they like; nested topics such as `fitness/sleep` group related data.

```text
finance/
  brokerage/     brokerage statements
  bank/          bank statements, card transactions
  budget/        receipts, subscriptions, bills
fitness/
  activities/    fitness tracker files
  workouts/      gym sessions: exercises, sets, reps, weights
  check-ins/     daily check-ins
  sleep/         sleep tracker exports
  nutrition/     meal logs, recipes
life/
  todo/          tasks, projects, recurring chores
  habits/        habit definitions, completions
  home/          maintenance log, appliances, warranties, manuals
  car/           service records, fuel log
reading/
  articles/      saved web pages, highlights
```

| Example app | Reads | Writes |
|---|---|---|
| Portfolio tracker | Trades derived from `finance/brokerage` | Nothing |
| Budgeting app | Transactions derived from `finance/bank`, plus `finance/budget` | Budget categories and rules |
| Fitness coach (AI) | `fitness/*`, `life/todo` and derived training history | Check-ins, goals, training plans; todo items marked done |
| Gym log | `fitness/workouts` | Gym sessions |
| Todo list | `life/todo` | Tasks |
| Habit tracker | `life/habits` | Completions |
| House maintenance tracker | `life/home` | Maintenance log entries |
| Car maintenance log | `life/car` | Service and fuel records |
| Reading archive | `reading/articles` | Highlights |

The portfolio tracker and the budgeting app share one bank-statement processor instead of each writing their own.

The payoff is in combining domains, with each piece potentially written by a different person:

- **Weekly planning:** an assistant reads the todo list, habits and sleep, then plans a realistic week.
- **Recovery:** gym sessions, sleep and nutrition feed a coach that adjusts the next session's weights.
- **Training follow-through:** the coach reads the gym log and checks the todo list to confirm supplements were taken, then marks the day's "gym workout" item done. Its grant lets it read and update todo items, not create or delete them.
- **Running costs:** car and house maintenance records join bank transactions to show the true cost of ownership.
- **Budget:** transactions, receipts and subscriptions reconcile into one budget.

Other domains fit the same pattern, for example health records, calendar, journal, media log, travel and contacts.

## Principles

Personal data is small: one owner, a few producers, tens of megabytes. That allows assumptions a general-purpose data platform can't make, which keep the architecture simple:

- Data can live in ordinary files instead of a database.
- Producers can submit the same content more than once, and storage deduplicates it.
- Projections can be rebuilt from scratch whenever needed.

The principles below follow from this. The [operating assumptions](01-storage.md#11-operating-assumptions) spell out the limits.

- **Files are authoritative.** Ordinary files in storage you choose are the source of truth: trivial to back up and port, and readable without special software.
- **Preservation.** Non-JSON documents keep their original bytes; JSON is stored in a deterministic, readable form.
- **Mostly simple stateless producers.** Identical resubmissions are deduplicated, which gives at-least-once delivery without producer state. Running the same importer hourly, or on every web app visit and submitting the same content, is safe.
- **Derived data is disposable.** Databases and indexes can always be rebuilt from the files.
- **Optional, domain-specific schemas.** No universal ontology.
- **Incremental adoption.** Any single component works independently.

## Key design choices

- **Deduplicate identical content in storage.** "Did my last upload succeed?" stops mattering: the importer resubmits, and identical content is a no-op. No checkpoints or idempotency keys are needed. Domain-level duplicates, such as the same trade, financial transaction or sleep log in two overlapping statements or exports, are left to whatever reads the data, because only it understands the domain. Sources that embed export timestamps produce new bytes; the importer should handle that.
- **Separate JSON identity from layout.** Identity is the hash of the RFC 8785 canonical form, so key order and whitespace don't matter. Files are stored pretty-printed from that same form, so they are human-readable and editable.
- **Exchange record batches, not databases.** JSON and JSONL can be read by almost any database engine, language or text editor; a database file ties consumers to one.
- **Persist AI output as records.** A check-in, budget plan or fitness goal is written as a JSON record in a topic you own. It survives a change of assistant, and other tools can use it.
- **Prefer reading raw files directly.** DuckDB or any other tool can query raw topics as they are, including joins and domain-level dedup, and agents can do the same through MCP. Processors are optional: add one only when that isn't enough, such as parsing PDF statements or binary activity files. Less code, and nothing to keep in sync.
- **Scope access by topic, operation and lineage.** A fitness coach sees fitness topics only. Derived data is checked against its inputs, because a harmless-looking summary can leak restricted sources. A write-only importer gets a uniform `accepted` response, so a leaked credential can't be used to probe the archive.

## Architecture

The components are designed to be mixed and matched. Storage is the foundation they all share; every other component is optional and can be adopted, replaced or left out independently. The smallest useful setup is a folder of files, a script that writes to it, and DuckDB reading it. Add the HTTP API when a producer can't write files directly, MCP when an assistant needs scoped access, and a processor when a format can't be read directly.

| Component | Does | Does not |
|---|---|---|
| Importer (outside these specs) | Obtain data, hold source credentials, submit documents | Dedup, analytics, UI |
| Storage ([01](01-storage.md)) | Topics, JSON normalization, raw dedup, optional validation | Analytics, acquisition |
| Processor ([02](02-projections.md)) | Parse opaque formats, publish shared datasets | Own original data |
| Ingestion API ([03](03-ingestion-api.md)) | Authenticated submission; producers set up their own topics | Query, UI |
| MCP adapter ([04](04-mcp.md)) | Scoped discovery, read, write, query | Broad filesystem access |
| Consumer | Present or query data | Dictate archive format |

## Specifications

| Spec | Covers |
|---|---|
| [01-storage](01-storage.md) | Layout, topics, JSON normalization, identity, dedup, records |
| [02-projections](02-projections.md) | Derived outputs, processors, publication |
| [03-ingestion-api](03-ingestion-api.md) | HTTP submission |
| [04-mcp](04-mcp.md) | Authorization model, AI tools, safe queries |

Only 01 is required. The others depend on it, not on each other, except that 03 uses the authorization model in 04 §3.

MUST, SHOULD and MAY are normative. Examples are illustrative. Names, SHA-256, paths and tool names are proposed defaults.

## Omissions

- **Not provided:** mandatory database or server, content-addressed store, universal schema, conversation archiving, proprietary container, sync protocol, cross-file transactions, multi-user operation.
- **Out of scope by design:** importers and source credentials (authentication, two-factor, scraping, terms of service); timezone, unit and currency conventions (each schema should document its own).
- **Still per domain:** data modelling; each query or processor decides what a trade or a workout is.
- **To be decided:** encryption at rest. Until then, files are protected only by their backend, and a hosted processor sees plaintext.

