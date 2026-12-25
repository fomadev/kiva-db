# KivaDB roadmap

What KivaDB contains is described in [DOCUMENTATION.md](DOCUMENTATION.md), and each version's changes in [CHANGELOG.md](CHANGELOG.md). This page lists what was considered and left for later, and why. Each item says what it would really take, so that decisions are made on facts.

## Delivered in 1.0.0 (for reference)

* Key-value, JSON documents, secondary indexes, queries and aggregates
* **Vector search** with in-memory vector indexes (exact search)
* **Redis protocol** on port 6379 (strings, counters, expiry, hashes, lists, transactions)
* **Optional value cache** in memory
* **Server-Sent Events** on `/v1/stream`, besides WebSocket
* **Official Node.js driver** (`drivers/node`), Rust client in the crate
* Shell with persistent history and Tab completion
* Kiva Studio: data browser, query builder with execution plans, similarity search, activity feed with alerts, users, server health
* Ready-made executables for Windows x64, Linux x64 and macOS Apple Silicon, and the Docker image `fomadev0/kiva-db`, published automatically for every version

## Delivered since (for reference)

* **1.0.1** `kivadb start` shows every port it opened
* **1.1.0** `kivadb update`, a daily check for new releases, `install.sh`
* **1.2.0** Editors may compact their own personal workspace
* **1.3.0** Redis compatibility complete enough to replace Redis as short-lived memory: Lua scripts (`EVAL`), RESP3, numbered databases, `EXPIRE` options, atomic counters across connections
* **1.4.0** **TLS** on every port with certificates checked by fingerprint, commands over several lines, `.kva` command files, `install.ps1` for Windows
* **1.5.0** **Encryption at rest**, **automatic failover**, **HNSW** vector index, **semantic cache**, Redis **sets, sorted sets and publish/subscribe**, `kivadb backup` / `restore`, `if not exists` / `if exists`
* **1.5.1** `config set` tells correctly whether a setting applies at once or at the next start; `help` lists the semantic cache, HNSW and failover commands
* **1.6.0** Queries with `and` / `or` / `not` and aggregates with `group by`; hash indexes; HNSW quantization (`sq8`), filtered search and `tune ... auto`; semantic cache invalidated by `depends`; Redis streams, blocking commands, `WATCH`, JSON commands and millisecond expiry; replication of every workspace; memory bounds; faster group commit
* **1.6.1** The message that refuses text where a vector is expected no longer contains runs of spaces
* **1.7.0** Conditions with `in`, `like` and `ilike`; **unique indexes**, on several fields and optionally `ignore case`, with a stable `UNIQUE` error; keys named by KivaDB with `add` (ObjectId format); Node.js driver 1.1.0 (`add`, `query`); a guide for applications coming from MongoDB
* **1.7.1** `kivadb run`, `source` and `script load` read files saved by Windows PowerShell (UTF-16, or UTF-8 with a byte order mark)
* **2.0.0** **Projects and collections**, with grants on a collection or a project; exact numbers (`int`, `float`, `decimal`); **dates, times and datetimes** with time zones and local formats; documents that keep the type of every value (storage format 3); random values and UUIDs; `order by`, a query planner and `explain analyze`; the **change journal**; NDJSON export and import; `kivadb doctor`; transactions tested against crashes at every step of a commit, and damaged files refused; the **Python driver**, and both drivers in extended mode ([DOCUMENTATION.md, what is new in 2.0](DOCUMENTATION.md#what-is-new-in-20))

## Left for 2.1

What 2.0.0 was designed to leave out, so that the release came first:

| Item | What it brings | What it takes |
| :--- | :--- | :--- |
| **Recovering a damaged data file** | Copy the records that are still readable of a file that KivaDB refuses to open into a new home, without touching the original | 2.0 refuses such a file and keeps every byte of it; a backup restores it. A tool reading the original only, checking every record and leaving out every transaction it cannot prove whole |
| **`kivadb relocate`** | Move the folders of collections made before 2.0 (`workspaces/<name>`) into the layout of 2.0 (`projects/<p>/<c>`) | A move that survives a stop in the middle, like `collection move` |
| **Grants on a prefix of keys** | Give an account `user:*` of a collection and nothing else | Every command checked against the keys it touches, queries and scans included |
| **Indexes on several fields that are not unique** | Serve `a = ... and b = ...` from one index | Composite keys in the B-tree indexes, which today only unique indexes have |
| **Full-text and hybrid search** | Find documents by words, and mix words with vector similarity | An inverted index per field, a ranking (BM25), and a way to combine its score with similarity |
| **A `duration` type** | Store "30 days" as a value | `+ 30 days` already shifts moments; a stored duration needs its own text form and arithmetic |
| **Power-cut tests** | Proof of what survives a power cut, not only a crash of the process | A machine or a file system that drops what was not synced, stopped at random |

### Finishing the managed hierarchy

2.0.0 ships the managed hierarchy (workspace, project, collection, each with a stable identity) as an opt-in preview: catalog, lifecycle, grants, local routing, `hierarchy/1` over TCP, REST under `/v2/workspaces` with revocable sessions, and RESP with `KIVA.USE`. What it still needs before it can serve production data, as the [readiness report](docs/testing/workspace-hierarchy-readiness.md) records:

| Item | What it brings | What it takes |
| :--- | :--- | :--- |
| **Drivers on the hierarchy** | The Node.js and Python drivers reach a managed collection by workspace, project and name | Negotiating `hierarchy/1`, handles per resource, and the same contract tests in both languages |
| **Push and subscriptions** | Live notifications and the change journal for managed collections | Subscriptions bound to a collection's identity, rechecked when a grant is revoked, with a resume position |
| **Backup and restore by level** | Save and restore one workspace, one project or one collection, with its identities and grants | A coherent snapshot of the catalog and the stores it names, checksums, and a restore that detects collisions and survives a stop |
| **Replication of managed collections** | Replicas and failover for the hierarchy, as the classic layout has them | The catalog and each managed store in the replication log, in order, with their identities |
| **`doctor` and reattachment** | Check a managed home, and bring back a retired resource | Read-only checks of the catalog against the stores, and a reattachment that never reuses an old grant |
| **Final migration** | Move a 1.x or 2.0 home to the hierarchy for good | A quiesced cutover that captures every write after the staged copy, verified, with a documented way back |
| **The hierarchy by default** | One model everywhere, without the preview options | A decision on compatibility: in 2.0, `workspace` is a name for a collection, kept until 3.0 |

## Next, in order of value

| Item | What it brings | What it takes |
| :--- | :--- | :--- |
| **Python driver on PyPI** | `pip install kivadb` | The driver is in `drivers/python` and tested in CI on the three systems; publishing needs the package name on PyPI and a token or a trusted publisher |
| **Vector indexes larger than memory** | Collections of vectors that do not fit in RAM even at one byte per number (`quantize sq8`) | Product quantisation (codebooks trained on the data, retrained as it changes) to shrink vectors further, or a disk-based graph (DiskANN, which needs another kind of graph and fast SSDs). The HNSW graph and its codes stay in memory |
| **Go and Java drivers** | Reach backend teams in those languages | Same protocol work as the Node.js driver, per language |
| **Very large Redis collections** | Sets, sorted sets, lists and streams of millions of members in one key | Today each one is a single KivaDB object, rewritten by every command (bounded by `resp.max_collection_members`). Millions of members need a structure of their own: one record per member in the log, an in-memory skip list or B-tree of the members, and compaction that understands them |
| **Kiva Studio on mobile** | Check alerts and act from a phone | Flutter already targets Android and iOS; the work is a phone-sized layout and store publishing. Push notifications when the app is closed need a server and Apple/Google accounts |
| **Kiva Studio on the web** | Use Studio from a browser, without installing anything | Browsers cannot open raw TCP sockets: the web version must go through the REST API, which then needs a session endpoint for transactions and subscriptions. Flutter's web target or a separate web app are both possible |
| **Saved passwords in Kiva Studio** | One-click connection to remote servers | Storing them in the operating system's keychain (Windows Credential Manager, macOS Keychain, Secret Service on Linux), never in a file |
| **More ready-made builds** | Executables for Linux on ARM (Raspberry Pi, ARM servers) and Intel Macs, and a Docker image for ARM | More entries in the release workflow (cross-compilation or ARM runners) and a multi-architecture Docker build (`docker buildx`) |
| **Kiva Studio installers** | Install Studio without Flutter: a Windows installer, a macOS app, a Linux package, with its own icon | A release workflow for the `kiva-studio` repository; signing the macOS and Windows builds needs Apple and Microsoft certificates |

## Considered and not planned, with reasons

| Idea | Why not now |
| :--- | :--- |
| **PostgreSQL protocol (PgWire) so that Prisma or DBeaver connect "without changing code"** | These tools do not only send queries: they read PostgreSQL's catalog (`pg_catalog`), expect tables, columns and SQL types, and generate SQL. Answering them means writing a SQL engine with a relational model, not a protocol adapter. That is a different product |
| **"Replace MySQL"** | KivaDB is not relational: no joins, no SQL, no foreign keys. It is a strong fit for caches, sessions, documents, AI memory, configuration and event data; applications built around relations and reports are better served by a relational database, possibly next to KivaDB |
| **RocksDB or Faiss (C++) inside KivaDB** | RocksDB would replace KivaDB's own storage engine rather than add to it, and both bring large C++ builds that make KivaDB harder to compile on every system. The Rust engine is the project's core and its point |
| **Assembly for the CRC32 checksums** | The `crc32fast` crate already uses the processor's dedicated instructions (SSE4.2 / PCLMUL on Intel and AMD, CRC on ARM). Hand-written assembly would add risk and no speed |
| **Plugins in WebAssembly, scripts in JavaScript or Python** | Lua already provides sandboxed, atomic scripts and triggers. A WebAssembly runtime (Wasmtime) is a large dependency; it becomes worth it when there is demand for plugins written in other languages |
| **"Time travel" (see a key's past values)** | The log does keep old versions, but compaction deletes them on purpose to reclaim space. Time travel needs a retention policy (keep N versions or N days), an index of versions, and disk budgeting |
| **MQTT, gRPC, GraphQL listeners** | Each is a protocol to maintain. The REST API, Server-Sent Events, WebSocket, the binary protocol and the Redis protocol already cover web, mobile, scripts and IoT gateways |
| **Clustering (sharding, Raft, quorum, distributed queries)** | A distributed database is a multi-year effort to get right. Replication with automatic failover covers safety, availability and read scaling for a single node's worth of data |
| **Kiva Studio cloud accounts** | Syncing settings and sending notifications through a FomaDev service means running that service: servers, security, privacy obligations and costs. Local remembered connections and the in-app activity feed cover the need without it |

## About a few claims

Some descriptions of KivaDB found online overstate things. For the record:

* **"Rust eliminates 100 % of memory bugs."** Safe Rust prevents whole classes of memory errors (buffer overflows, use-after-free, data races). It does not prevent logic errors, and code that binds to C (such as the embedded Lua) is outside that guarantee. KivaDB's reliability comes from the language *and* from its tests (crash recovery, corruption detection, concurrency).
* **"Faster than Redis."** Redis keeps everything in memory and is extremely optimised. KivaDB writes every change to disk before answering and checks every record's checksum on read. It is fast, and durable by default; it is not designed to beat Redis on raw in-memory speed.
* **"Multi-model."** True for key-value, documents and vectors, which share the same keys, files, transactions and permissions. Time series are supported in the sense that sorted keys make time ranges cheap (`range "log:2026-10-15T09" to "log:2026-10-15T10"`), not through a dedicated time-series engine.
 