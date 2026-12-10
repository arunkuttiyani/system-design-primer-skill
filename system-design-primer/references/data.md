# Data storage and databases

Last reviewed: December 2026.

Open this when choosing a datastore, or designing consistency, replication, sharding or recovery.

## Decision table: which datastore when

| Need | Default | Choose otherwise when |
|---|---|---|
| General OLTP | PostgreSQL or MySQL, one primary | Measured write, storage or blast-radius limit |
| Writes beyond one primary | Vitess, Citus or application sharding | Cross-shard ACID needed: distributed SQL |
| Multi-region, no lost writes | Consensus store: Spanner, Aurora DSQL, CockroachDB, DynamoDB strong global tables | Some loss acceptable: async replication |
| Known key access at huge scale | DynamoDB | Self-run: Cassandra or ScyllaDB |
| Flexible documents | Postgres JSONB | MongoDB for document-first apps; DynamoDB for pure key access |
| Cache, counters, leaderboards | Valkey or Redis | Memcached if very simple |
| User-facing analytics | ClickHouse, Druid or Pinot | Small data: Postgres or Timescale |
| BI and data science | Warehouse or Iceberg lakehouse | Hudi or Delta by ecosystem and update pattern |
| Text or log search | OpenSearch or Elasticsearch | Modest corpus: Postgres full-text |
| Embeddings | pgvector | Cold: S3 Vectors; high QPS: dedicated engine |
| Blobs and archives | Object storage | Lower latency: single-zone class |

## Consistency models and isolation

Name guarantees per operation; "strong" and "eventual" are too coarse.

| Model | Promise | Cost or gap |
|---|---|---|
| Strict serializable | Serial order respecting real time | Coordination latency |
| Serializable | Equal to some serial order | Blocking or aborts; no real-time promise |
| Snapshot isolation (SI) | Reads a fixed snapshot | Allows write skew |
| Linearizable | One object acts as a single real-time copy | No multi-object transactions |
| Causal | Cause seen before effect | At best "sticky" available: client keeps its replica |
| Read-your-writes | You see your own writes | Nothing about others' writes |
| Eventual | Replicas converge once writes stop | Stale, out-of-order reads |

- **Defaults differ.** PostgreSQL defaults to Read Committed; its Repeatable Read is SI; its Serializable aborts with SQLSTATE 40001. CockroachDB is serializable by default. Aurora DSQL gives SI with optimistic concurrency control (OCC). On 40001, retry the whole transaction.
- **Managed can differ from upstream.** Jepsen (April 2025) found tested versions of RDS for PostgreSQL Multi-AZ *clusters* violated SI, apparently from differing commit-visibility order on standbys. The writer endpoint may restore it.
- **When:** money, inventory and cross-row invariants need serializable plus bounded retries and idempotency keys, or constraints and locks. Feeds can be weaker, with read-your-writes for the actor.
- **Failure modes:** retry storms; assuming "Repeatable Read" means serializable.

**Replica lag.** After a write, read that user from the primary, pin the session briefly, or wait for the replica to reach the commit position (`WAIT FOR LSN` in PostgreSQL 19, as of December 2026). Cost: primary load, session state or latency.

## CAP and PACELC

PACELC: if **P**artitioned, choose **A**vailability or **C**onsistency; **E**lse choose **L**atency or **C**onsistency.

- The "else" branch governs normal operation: synchronous replication costs latency, asynchronous costs staleness.
- CAP's "C" means only linearizability, and many systems fit neither CP nor AP. Drop the labels.
- Name the knob (commit mode, quorum, follower reads) and what users see when it turns.
- Cost: a per-system label is still coarse; choices are often per request.

## Replication

Buys availability and read capacity, not write scale.

### Single-leader (default)

- **When:** most OLTP.
- **Costs:** replica lag; split-brain on bad failover; a stuck replication slot piles up WAL and can fill the disk; many replicas load the primary. Synchronous mode adds write latency; asynchronous can lose acknowledged writes on failover.
- **Cascading replicas** relieve fan-out but complicate failover.
- **Alternative:** consensus replication when failover must be automatic and lossless.

### Multi-leader

- **When:** local writes in several regions, or offline clients.
- **Costs:** conflicts. Choose last-writer-wins (loses data), CRDTs or application merge.
- **Alternative:** give each user or tenant a home region, or use consensus-based SQL.

### Leaderless / quorum

Dynamo style (Cassandra): consistent hashing with virtual nodes, replication factor (RF), per-request consistency level, hinted handoff, read repair, Merkle-tree repair.

- **When:** high write availability and simple key access.
- **Rule:** R + W > RF makes read and write sets overlap.
- **Costs:** overlap is not linearizability; last-writer-wins timestamps drop concurrent updates; a per-datacenter quorum (`LOCAL_QUORUM`) overlaps only within that datacenter; repair is ongoing work.
- **Alternative:** a leader-based store when you need compare-and-set or invariants.

### Consensus (Raft, Paxos)

One group per range or tablet; a majority commits. Used by Spanner (with TrueTime clocks), CockroachDB, YugabyteDB and TiKV.

- Three replicas tolerate one failure; five, two.
- **Costs:** a majority round trip per commit; a distant leader or cross-region quorum sets the latency floor; losing a majority stops writes.
- **Alternative:** single-leader async when latency matters more than a small loss window.

## Scaling a single primary before sharding

Go in order; stop when the problem is gone.

| Step | Solves | Cost / failure mode |
|---|---|---|
| 1. Fix queries and indexes | Wasted CPU and IO | Every index slows writes and takes space |
| 2. Pool connections | Connection storms, memory | PgBouncer transaction mode breaks `SET`, session advisory locks, `LISTEN`, SQL `PREPARE` |
| 3. Cache, with a lease so one caller refills a miss | Read load | Staleness, invalidation, cold-cache stampede |
| 4. Read replicas with read-your-writes routing | Read capacity | Lag, routing logic, WAL fan-out |
| 5. Split vertically by table group | Write load, size | No joins or transactions across groups |
| 6. Move write-heavy partitionable workloads out | Primary write load | A second system; data movement |
| 7. Shard or adopt distributed SQL | Write capacity | See next sections |

OpenAI reported (January 2026) about 800 million users on one PostgreSQL primary with nearly 50 read replicas. Pain: MVCC bloat, connection and cache-miss storms, replica fan-out, table rewrites. Defences: pooling, rate limits, priority isolation, cache leases, short schema-change timeouts, and putting new write-heavy tables elsewhere.

## Sharding strategies

Sharding trades simplicity for write capacity, and the key decides everything.

| Strategy | Use when | Cost / risk |
|---|---|---|
| Hash | Even load, point access | Range scans scatter |
| Range | Scans, locality | Monotonic keys create hot ranges; needs auto-split |
| Directory (lookup table) | Per-tenant placement control | Directory must be highly available and cached |
| Consistent hashing with virtual nodes | Elastic caches, Dynamo-style stores | Token metadata; uneven keys still hurt |
| Rendezvous (highest `hash(key, node)` wins) | Small or medium node sets | O(n) per lookup in basic form |

**Design rules**
- Pick a high-cardinality key that matches the main access path.
- Create many logical shards and map them onto fewer machines. Prove routing logically before moving data physically.
- Colocate tables that are joined or transacted together.
- Expect scatter-gather for queries without the key.
- Time-ordered IDs (UUIDv7) help B-tree locality but can create hot ranges in range-sharded or OCC systems.

**What do-it-yourself sharding gives up:** atomic cross-shard transactions, cross-shard foreign keys and unique constraints, free-form joins.

**Online resharding:** copy with logical replication (build indexes afterwards), catch up, verify with diffs or dark reads, pause writes briefly, switch routing, replicate in reverse for rollback. Cost: double capacity and a short write pause.

**Tools and examples**
- Vitess (MySQL): query router and online resharding. Slack moved to it from workspace-keyed shards because large customers made hot shards. Cost: another distributed system.
- Citus (Postgres): row-based by `tenant_id`, or schema per tenant. Cost: limited, slower cross-shard queries.
- In-house: Figma (query proxy) and Notion (logical shards on fewer hosts). Cost: you own router, migrations and tooling.

## Hot partitions and celebrity keys

Skew, not volume, causes hot spots; adding nodes does not help one capped key.

| Mitigation | Cost |
|---|---|
| Coalesce identical reads, routing by key to one instance | Extra service layer |
| Cache with leases | Staleness |
| Split the key with a suffix or time bucket | Reads fan out and merge |
| Isolate heavy tenants on their own shard | Placement directory |
| Rate limit per key or tenant | Rejected requests |

Discord keys messages by channel plus time bucket and coalesces reads. Notion still saw outlier workspaces after resharding.

## Distributed SQL (NewSQL)

Automatic range or hash sharding, consensus per shard, ACID across shards, online rebalancing.

- **Spanner:** Paxos plus TrueTime; strict serializable by default.
- **CockroachDB** (check licence) and **YugabyteDB:** Raft-replicated ranges or tablets.
- **TiDB:** stateless SQL over a row store plus columnar learner.
- **Aurora DSQL:** serverless, active-active, OCC at commit.
- **Aurora PostgreSQL Limitless:** routers plus shards.

AlloyDB disaggregates Postgres but keeps **one primary**, so it does not scale writes horizontally.

- **When:** multi-region strong consistency or zero data loss; cross-shard transactions; built-in rebalancing and failover; greenfield.
- **Costs:** commit latency; OCC aborts on contended keys; transaction limits (see volatile table); lock-in or licence risk; gaps in extensions and tooling.
- **Alternative:** sharded Postgres or MySQL when single-shard latency, extensions, team expertise or migration risk matter more. Figma stayed on Postgres for such reasons.

## NoSQL families

Model from access patterns; new queries may need new tables or backfills.

| Family | Fits | Cost |
|---|---|---|
| Key-value (DynamoDB, Redis/Valkey) | Lookup by key | Weak ad hoc querying |
| Document (MongoDB) | Aggregates read and written together | Duplication; shard key hard to get right |
| Wide-column (Cassandra, ScyllaDB) | High write volume, partition plus sort key | Query-first tables, compaction, repair |
| Graph | Multi-hop traversals | Hard to partition |

**DynamoDB**
- Single-table design suits fetching entity types together; multi-table suits differing backup, encryption or lifecycle needs.
- Global tables default to eventual mode: async, last-writer-wins, transactions atomic only within a region.
- Strong mode gives zero RPO. Costs (as of December 2026): exactly three regions (three replicas, or two plus a witness), starts from an empty table, no transactions, TTL or local secondary indexes; conflicting cross-region writes fail and need retry.

**Cassandra and ScyllaDB**
- Cassandra 5.0 added storage-attached indexes and vector search; Accord multi-partition transactions are planned for 6.0, which is not GA (as of December 2026).
- ScyllaDB is Cassandra-compatible without a JVM; Discord reported fewer nodes and lower tail latency after switching.
- Costs: eventual consistency by default; ScyllaDB is source-available, with Raft strong consistency still experimental (as of December 2026).

**MongoDB.** Judge shard keys by cardinality, frequency and monotonicity; resharding is heavy.

**Redis and Valkey.** A licence change forked Valkey, and features now diverge. Choose on licence, managed support and features. Cost: memory-bound, with configuration-dependent durability.

## Storage engines: B-tree vs LSM

| | B-tree (PostgreSQL, InnoDB) | LSM (RocksDB, Cassandra) |
|---|---|---|
| Write path | Update pages in place, plus WAL | Log and memtable; flush immutable sorted files |
| Strength | Predictable reads and range scans | Cheap sequential writes |
| Cost | Random writes, page splits, bloat | Background compaction, extra read work, tombstones, write stalls |

- **Amplification:** read, write, space; you cannot minimise all three.
- **Compaction:** leveled saves space but writes more; tiered/universal writes less but raises read and space amplification and needs large temporary space.
- **Alternative:** columnar sorted parts for analytics. ClickHouse MergeTree is not a classic LSM (no memtable, sparse index), so batch inserts.

## Object storage

A durable layer for lakehouses and databases. Amazon S3 as example:

- Strong read-after-write and list consistency since December 2020; single-key updates are atomic. No cross-key transaction. Plain concurrent PUTs are last-writer-wins. Bucket configuration is still eventual.
- **Conditional writes:** `If-None-Match: *` creates only if absent; `If-Match` on the ETag gives compare-and-swap. Losers get 412; races with deletes can give 409 or 404. This supports commit pointers, manifests and leases without a separate lock database. Add fencing tokens for leader election.
- **Costs:** high latency per request, per-request charges, throughput that scales gradually per prefix with 503 "Slow Down" meanwhile.
- **Failure mode:** chatty small IO; batch and cache.
- **Single-zone low-latency classes** (S3 Express One Zone) trade away multi-AZ redundancy.
- **Alternative:** a database for small, frequently updated records.

## Analytics and lakehouse

Keep analytics off the primary: change data capture (CDC), a log, then warehouse or lake.

| Option | Use for | Cost / weakness |
|---|---|---|
| ClickHouse | Large scans, user-facing | Weak point lookups, tiny inserts, updates; no automatic rebalancing |
| Druid, Pinot | High-concurrency OLAP | Many moving parts |
| Snowflake, BigQuery | BI; storage separate from compute | Consumption cost, lock-in |
| Iceberg | Open multi-engine tables | Compaction, snapshot cleanup (S3 Tables automates) |
| Delta Lake | ACID, time travel on object storage | Ecosystem fit |
| Hudi | Upsert-heavy, incremental | Tuning |

Notion, with update-heavy data, runs Debezium to Kafka to Hudi on S3. Failure modes: small files, CDC schema drift, stale dashboards.

**Time-series:** partition by time, expire by dropping partitions, roll up old data, bound label cardinality. Options: Timescale hypertables, ClickHouse, MongoDB time-series collections, time-bucketed wide rows. Cost: late data and high cardinality are painful.

## Search and vector

**Search.** Treat OpenSearch or Elasticsearch as a derived index fed by CDC or an outbox. Costs: lag, full reindexes, another cluster. Alternative: Postgres full-text for modest corpora. Hybrid keyword plus vector retrieval is common.

**Vector search**

| Option | Gain | Cost |
|---|---|---|
| pgvector exact (default) | Perfect recall | Slows with rows |
| HNSW index | Better speed/recall | Memory, slow build |
| IVFFlat index | Cheaper build | Weaker recall |
| S3 Vectors | Cheap, infrequent queries | Latency |
| Dedicated engine | High QPS | Another system |

- Start in the database you already run; move on measured recall, latency, throughput or cost.
- Selective filters can return too few rows; pgvector iterative scans help.
- Shrink indexes with half precision or binary quantization plus re-ranking.
- Approximate indexes change results: monitor recall.

## Derived data: schema, CQRS, materialized views

- Relational: normalise first, denormalise on measured need. Key-value and wide-column: design from queries.
- **CQRS** splits write and read models. Cost: complexity, staleness. Skip for simple CRUD.
- **Transactional outbox:** write event and data in one transaction, publish later. Cost: a relay, and duplicates, so consumers must be idempotent.
- **Materialized views:** set a freshness target and keep them rebuildable. Cost: refresh load.

## Multi-tenancy

| Model | Gains | Costs |
|---|---|---|
| Silo: database per tenant | Isolation, per-tenant restore | Money, fleet operations |
| Bridge: schema per tenant | Customisation | Catalog bloat, migrations across schemas |
| Pool: shared tables with `tenant_id` | Density, simple deploys | Noisy neighbours, data-leak risk |

- **Default:** pool plus row-level security (RLS), `tenant_id` leading indexes and shard key, per-tenant quotas, silo tier for large or regulated customers.
- **RLS traps (PostgreSQL):** superusers, `BYPASSRLS` roles and table owners (unless `FORCE`) bypass it; uniqueness and foreign-key checks ignore it. With pooled connections use `SET LOCAL` so the tenant setting ends with the transaction.
- Edge databases such as Cloudflare D1 suit database-per-tenant; cost: small size cap per database.

## Backup and point-in-time recovery

Replication is not backup: it copies mistakes too.

- **PostgreSQL PITR:** base backup plus unbroken WAL archive, replayed to a target time on a new timeline. `pg_dump` cannot do it. Costs: archive storage; a failing archive command can fill the disk and stop the server.
- **Managed:** Aurora and DynamoDB restore into a new cluster or table, so plan the cutover.
- Set recovery point (RPO) and recovery time (RTO) as numbers. Rehearse restores. Keep an isolated immutable copy.
- Plan rebuilding of caches, search indexes and other derived stores.
- Cost: tighter RPO and RTO cost more.

## Changed since the 2017 primer

- Say primary/replica; MySQL 8.4 removed the old master/slave statements.
- "Pick CP or AP" gives way to PACELC and named consistency models.
- Sharding means logical shards, online resharding and hot-key handling, and is usually delayed.
- Denormalisation now comes with CQRS, CDC and freshness budgets.
- New ground: distributed SQL, serverless databases, vectors, lakehouses, object storage as substrate, PITR, pooling, multi-tenancy, licence risk.

## Interview one-liners

- "CAP covers partitions; PACELC covers the rest of the year."
- "Linearizable is about one object and the clock; serializable is about transactions and an order."
- "Replicas scale reads, not writes."
- "Snapshot isolation still lets two doctors both go off call."
- "Hot key: coalesce, cache, split, isolate."
- "LSM makes writes cheap and sends the bill to compaction."
- "Distributed SQL trades cross-shard bugs for commit latency."
- "A vector index is approximate: measure recall."
- "An unrestored backup is a hope."

## Volatile facts (verify before quoting)

| Fact | As of | Source URL |
|---|---|---|
| PostgreSQL 19 released with `WAIT FOR LSN` | Dec 2026 | https://postgresql.org/about/news/postgresql-19-released-3449 |
| MySQL 9.7 is the LTS after 8.4 | Apr 2026 | https://dev.mysql.com/doc/relnotes/mysql/9.7/en/news-9-7-0.html |
| DSQL: 3,000 modified rows and 10 MiB per write transaction; 5-minute transactions; 60-minute connections; 10 TiB default storage, 256 TiB on request | Dec 2026 | https://docs.aws.amazon.com/aurora-dsql/latest/userguide/CHAP_quotas.html |
| CockroachDB free "Core" retired; free licence limited (under $10M revenue, students, individuals) | Nov 2024 | https://www.cockroachlabs.com/blog/enterprise-license-announcement/ |
| DynamoDB: 400 KB items; 40,000 read and write units default per table; 20 global and 5 local secondary indexes by default | Dec 2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ServiceQuotas.html |
| DynamoDB per partition: 3,000 read units/s, 1,000 write units/s | Dec 2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-design.html |
| Cassandra latest GA is 5.0.9; no 6.0 GA listed | Dec 2026 | https://cassandra.apache.org/_/download.html |
| ScyllaDB source-available from 2025.1 | Dec 2024 | https://www.scylladb.com/2024/12/18/license/ |
| Redis 8 added AGPLv3 option | May 2025 | https://www.theregister.com/2025/05/01/redis_returns_to_open_source/ |
| pgvector indexable dimensions: 2,000 `vector`, 4,000 `halfvec` | Dec 2026 | https://github.com/pgvector/pgvector |
| S3: at least 3,500 writes/s and 11,000 reads/s per partitioned prefix; small objects ~100-200 ms | Dec 2026 | https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance.html |
| S3 Vectors: sub-second infrequent queries, as low as ~100 ms frequent (vendor claim) | Dec 2026 | https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors.html |

## Sources

- https://github.com/donnemartin/system-design-primer
- https://docs.oracle.com/cd/E17952_01/mysql-8.4-relnotes-en/news-8-4-0.html
- https://martin.kleppmann.com/2015/05/11/please-stop-calling-databases-cp-or-ap.html
- https://www.cs.umd.edu/~abadi/papers/abadi-pacelc.pdf
- https://jepsen.io/consistency/models
- https://jepsen.io/analyses/amazon-rds-for-postgresql-17.4
- https://www.postgresql.org/docs/current/transaction-iso.html
- https://docs.cockroachlabs.com/docs/stable/demo-serializable
- https://docs.aws.amazon.com/aurora-dsql/latest/userguide/working-with-concurrency-control.html
- https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html
- https://arxiv.org/abs/2004.05074
- https://docs.cloud.google.com/spanner/docs/true-time-external-consistency
- https://docs.cockroachlabs.com/docs/stable/architecture/overview
- https://docs.yugabyte.com/preview/architecture/
- https://docs.pingcap.com/tidb/dev/tidb-architecture
- https://docs.aws.amazon.com/aurora-dsql/latest/userguide/disaster-recovery-resiliency.html
- https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/limitless-architecture.html
- https://docs.cloud.google.com/alloydb/docs/overview
- https://www.pgbouncer.org/features.html
- https://openai.com/index/scaling-postgresql/
- https://www.notion.com/blog/sharding-postgres-at-notion
- https://www.notion.com/blog/the-great-re-shard
- https://www.figma.com/blog/how-figmas-databases-team-lived-to-tell-the-scale/
- https://slack.engineering/scaling-datastores-at-slack-with-vitess/
- https://vitess.io/docs/overview/whatisvitess/
- https://vitess.io/docs/reference/vreplication/reshard/
- https://www.citusdata.com/blog/2023/07/18/citus-12-schema-based-sharding-for-postgres/
- https://en.wikipedia.org/wiki/Rendezvous_hashing
- https://discord.com/blog/how-discord-stores-trillions-of-messages
- https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/data-modeling-foundations.html
- https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/V2globaltables_HowItWorks.html
- https://cassandra.apache.org/_/blog/Apache-Cassandra-5.0-Announcement.html
- https://www.instaclustr.com/blog/apache-cassandra-6-accord-transactions-what-you-need-to-know/
- https://www.scylladb.com/2026/06/24/raft-strong-consistency/
- https://www.mongodb.com/docs/manual/core/sharding-shard-key/
- https://www.theregister.com/2025/05/15/a_year_of_valkey
- https://github.com/facebook/rocksdb/wiki/RocksDB-Overview
- https://github.com/facebook/rocksdb/wiki/Compaction
- https://clickhouse.com/docs/en/development/architecture
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html
- https://aws.amazon.com/about-aws/whats-new/2020/12/amazon-s3-now-delivers-strong-read-after-write-consistency-automatically-for-all-applications
- https://aws.amazon.com/about-aws/whats-new/2024/08/amazon-s3-conditional-writes
- https://aws.amazon.com/about-aws/whats-new/2024/11/amazon-s3-functionality-conditional-writes
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html
- https://aws.amazon.com/s3/storage-classes/express-one-zone/
- https://www.notion.com/blog/building-and-scaling-notions-data-lake
- https://druid.apache.org/docs/latest/design/architecture/
- https://docs.pinot.apache.org/basics/concepts
- https://docs.snowflake.com/en/user-guide/intro-key-concepts
- https://docs.cloud.google.com/bigquery/docs/storage_overview
- https://iceberg.apache.org/spec/
- https://docs.databricks.com/aws/en/delta/
- https://hudi.apache.org/docs/overview
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables.html
- https://www.tigerdata.com/docs/use-timescale/latest/hypertables
- https://opensearch.org/blog/
- https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs
- https://www.postgresql.org/docs/current/ddl-rowsecurity.html
- https://www.postgresql.org/docs/current/continuous-archiving.html
- https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-pitr.html
