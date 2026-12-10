# How real systems are built now

Last reviewed: December 2026.

Open this when an answer needs real-company evidence or a 2017-primer example needs updating.

Figures and vendor choices are as of each entry's year; quote the year. A company is an example, not proof the technique fits.

## Problem -> pattern -> who uses it

| Problem | Pattern | Who uses it |
|---|---|---|
| One relational primary, read-heavy load | Replicas, pooling, caching, workload isolation | OpenAI |
| One primary, hot tables or domains | Vertical (functional) partitioning | Figma, GitHub |
| Writes or table size exceed one node | Sharding on a tenant or entity key | Notion, Slack, Figma, Shopify, Robinhood |
| Moving data with no downtime | Backfill, catch-up, compare, switch per unit | Stripe, Discord, Notion, Uber, Airbnb |
| Hot key or cache-miss stampede | Request coalescing, cache locks, leases | Discord, OpenAI, Meta |
| Derived stores drift from the source | Change data capture (CDC) from the database log | Notion, Stripe, Meta |
| Bursts overwhelm workers or storage | Durable log as buffer | Slack, Airbnb, DoorDash |
| One bad zone or tenant hurts everyone | Cells, pods, zone drains | Slack, Shopify, Robinhood |
| Retried writes double-charge | Idempotency keys, jittered backoff | Stripe |
| Money must be explainable | Append-only double-entry ledger | Stripe |
| Overload takes down critical traffic | Layered rate limits and load shedding | Stripe, DynamoDB, OpenAI |
| Many users edit one object | One authoritative process per object | Figma, Cloudflare |
| Global audience watches one live event | Redundant encoders, smart origin, CDN | Netflix |
| One noisy event stream stalls others | Separate topic and pipeline per event type | DoorDash |
| Huge candidate set for a feed | Retrieve, then rank in stages | Instagram (unverified) |
| Location matching and pricing | Hexagonal grid cell IDs | Uber |
| Service sprawl or tangled monolith | Modular monolith with enforced boundaries | Shopify |

## Cross-company patterns

| Pattern | Design rule | Cost / failure mode |
|---|---|---|
| Delay sharding | Replicas, cache, pooling, vertical splits first | Primary stays a write ceiling; sharding under pressure is harder |
| Tenant-aligned shards | Pick the key most queries stay within; logical shards before physical | Cross-shard joins, transactions and unique keys get weak or vanish; big tenants create hot shards |
| Reversible, verified migration | Dual-run, compare, cut over per unit, keep a way back | Months to years of double running and double cost |
| Log as backbone | Producers append; consumers derive their own state | Lag, ordering limited to a partition, replay and dedup logic |
| CDC over app-managed invalidation | Derive caches, search and lakes from committed changes | Pipeline lag; schema changes ripple downstream |
| Coalescing, locks, leases | Defend hot keys where the key is visible | Extra hop or waiting; a slow leader slows all followers |
| Measured consistency | Set an error budget and monitor violations | Checkers and reconciliation are systems of their own |
| Cells and drains | Make each failure domain removable by one switch | Spare capacity, duplicated stacks, routing layer to protect |
| Single authority per object | Serialize in one place before reaching for CRDTs | Per-object throughput ceiling; failover and reconnect needed |
| Layered admission control | Shed low-priority work first | Priorities to maintain; wrong limits reject good traffic |
| Control-plane safety | Validate and stage generated config; kill switches; no circular dependencies | Slower rollouts; fail-open versus fail-soft must be decided per path |
| Failure rehearsal | Load tests plus fault injection and game days | Engineering time and controlled production risk |
| Memory-safe language at hot or exposed points | Use Rust or similar where latency or parsing risk is high | Rewrite cost; errors still need handling |

## Relational databases at scale

**OpenAI: Postgres behind ChatGPT** (2026)
- Problem: load grew over 10x in a year; about 800M users, millions of QPS, mostly reads.
- Decisions: one Azure PostgreSQL primary with hot standby, about 50 multi-region replicas, PgBouncer (connect time 50 ms to 5 ms), cache locking so one request refills a miss, workload tiers on separate instances, rate limits at several layers. Shardable write-heavy work moves to sharded stores such as Cosmos DB; no new tables in Postgres.
- Trade-off: MVCC write amplification and vacuum cap writes; an image-generation launch write spike caused the one SEV-0 in 12 months.
- Lesson: review ORM SQL, avoid large joins, time-limit schema changes, throttle backfills, prevent retry storms.

**Figma: horizontal sharding** (2024)
- Problem: about 100x database growth from 2020 to 2024 hit vacuum and IOPS limits.
- Decisions: vertical partitions first. Related tables share a hashed shard key (user, file or org). A Go proxy in front of PgBouncer parses SQL, routes, scatter-gathers, hedges and sheds load. Logical shards (Postgres views, reversible by config) preceded physical splits.
- Trade-off: no atomic cross-shard transactions or cross-shard unique and foreign keys; about 90% of common query shapes supported. Other databases were rejected for migration risk and lost Postgres expertise.
- Lesson: make sharding reversible. The first horizontal split (September 2023) had about 10 s of partial primary unavailability.

**Notion: sharding, then a data lake** (2021-2024)
- Problem: stalled VACUUM, transaction-ID wraparound risk; later, costly analytics on update-heavy data. Blocks grew from 20B+ (2021) to 200B+ (2024).
- Decisions: application routing by workspace ID. 480 logical shards on 32 databases (2021), later 96 databases with 5 shards each (2023). Migration used an audit log with catch-up (logical replication could not keep up), dark reads and a reverse log. Lake: Debezium CDC, Kafka, Hudi on S3, Spark.
- Trade-off: routing logic lives in the application; the lake is a second platform to run.
- Lesson: fix the logical shard count and move hardware; shard before forced to.

**Slack: Vitess** (2020)
- Problem: workspace-per-shard MySQL created hot spots.
- Decisions: Vitess, resharding by entity such as channel ID; validated with backfill, double writes and read diffing. About 2.3M peak QPS, median 2 ms, p99 11 ms.
- Trade-off: queries must respect the new shard keys; a routing layer to operate.
- Lesson: the tenant is not always the right key when tenants differ widely in size.

**GitHub: partitioning and upgrade** (2021-2023)
- Problem: shared tables coupled unrelated features. 1,200+ MySQL hosts, 300+ TB, about 5.5M QPS (2023).
- Decisions: group tables into schema domains, lint out cross-domain joins and transactions, then move them with Vitess or a custom cutover pausing writes for tens of ms. For MySQL 8.0: upgrade replicas, promote, keep replication back to 5.7 for rollback.
- Trade-off: the upgrade took over a year.
- Lesson: draw boundaries in code before moving data.

**Robinhood: account shards** (2021)
- Problem: one brokerage database could not take peak load, which rose from 100K to 750K requests/s between December 2019 and June 2020.
- Decisions: kept Postgres; sharded by account with a full stack per shard, a router, an aggregation layer, and Kafka consumers that keep only their own accounts. 1 to 10 shards.
- Trade-off: cross-account views need aggregation; many stacks to run.
- Lesson: full-stack shards limit blast radius.

## Purpose-built and managed data stores

**Discord: messages** (2022 migration, 2023 post)
- Problem: Cassandra hot partitions and JVM garbage-collection pauses. 177 nodes held trillions of messages in early 2022.
- Decisions: partition by (channel, time bucket). Rust data services between API and database coalesce identical reads, with consistent-hash routing by channel. Moved to ScyllaDB: 72 nodes at 9 TB each; historical-read p99 from 40-125 ms to about 15 ms.
- Trade-off: an extra network hop buys hot-key protection.
- Lesson: swapping the database was not enough; ScyllaDB can still have hot partitions.

**Discord: search** (2017)
- Elasticsearch split into application-sharded clusters, servers indexed lazily on first search, message bodies left in the primary store; about 26B documents.
- Trade-off: first search of a server waits for indexing. Lesson: index only what is used.

**Meta: TAO and Memcache** (2013, 2022)
- Problem: read-dominated social graph at over 10B requests/s (TAO, 2022).
- Decisions: objects and associations in cache tiers over MySQL, one primary region per shard. Memcache leases stop stale sets and herds (peak database load for herd-prone keys fell from 17K/s to 1.3K/s), about 1% spare "gutter" servers absorb failures, a daemon invalidates from the commit log (2013).
- Trade-off: eventual consistency.
- Lesson: measure it. Meta's Polaris checker tracks client-visible violations; TAO improved from six to ten nines at five minutes (2022).

**Amazon DynamoDB** (2022 paper)
- Problem: predictable latency at any scale; peak 89.2M requests/s on Prime Day 2021.
- Decisions: partitions replicated with Multi-Paxos, leaders serve writes and strong reads, log-only replicas aid durability, request routers, global admission control. This is not the 2007 leaderless Dynamo design.
- Trade-off: per-partition caps throttled skewed load, leading to bursting, adaptive capacity and on-demand tables.
- Lesson: decouple capacity from partition count. In October 2025 a race in DNS automation emptied the regional endpoint record, and knock-on EC2 and load-balancer failures outlasted the DNS fix by many hours.

**Amazon S3: strong consistency** (2021 post)
- Problem: eventual consistency forced client workarounds.
- Decisions: made the metadata cache coherent rather than bypassing it, tracked per-object operation order, added a small in-memory witness the cache checks before serving.
- Trade-off: verification (proofs, model checking) cost more effort than implementation.
- Lesson: strong consistency can ship at huge scale; S3 held hundreds of trillions of objects across 36 regions (2025).

**Uber: Docstore and LedgerStore** (2021, 2024)
- Decisions: Docstore, evolved from append-only Schemaless, has a stateless query layer over Raft-replicated MySQL partitions (3-5 nodes), strict serializability per partition, CDC and materialized views. Over a trillion ledger entries (a few PB) moved from DynamoDB to in-house LedgerStore using shadow reads, offline Spark comparison and fallback reads.
- Trade-off: owning a store; a two-year ledger move. Transaction guarantees stop at the partition.
- Lesson: set an explicit accuracy budget before a huge migration.

**Airbnb: Mussel v2** (2026)
- Problem: replacing a key-value store at over 1 PB; 100K+ streaming writes/s per cluster, p99 reads under 25 ms.
- Decisions: stateless dispatcher; writes go to Kafka first and apply in order; range sharding with pre-splitting replaces hashing; consistency chosen per namespace. Migration: bootstrap, checksum, catch-up, dual write, shadow, role reversal, per-table cutover.
- Trade-off: log-first writes are not visible instantly; range shards need split management.
- Lesson: keep every step reversible; pre-split to avoid ingest hot spots.

**Dropbox: Magic Pocket** (2016, design still instructive)
- Decisions: immutable blocks up to 4 MB in 1 GB buckets, replicated or erasure-coded across at least two zones, indexed in sharded MySQL.
- Trade-off: central coordination over complex consensus.
- Lesson: immutability makes storage much simpler.

## Money, transactions and correctness

**Stripe: safe APIs** (2017)
- Problem: retries and traffic spikes on payment APIs.
- Decisions: clients send an `Idempotency-Key` on POSTs and get the stored result on retry; exponential backoff with jitter. Four limiters: per-user token bucket in Redis, concurrent-request limiter, fleet load shedder reserving critical capacity, worker-level shedder.
- Trade-off: key state to store and expire; limiters fail open, so they cannot be the only defence.
- Lesson: dark-launch limits and keep kill switches.

**Stripe: Ledger** (2024)
- Problem: prove where money moved across many systems.
- Decisions: immutable double-entry event log, money movement modelled as state machines, corrections by revert and reprocess. About 5B events a day, over 99.9999% of money movement explainable.
- Trade-off: storage grows forever; needs a data-quality platform.
- Lesson: design for bounded imperfection and measure it.

**Stripe: DocDB migrations** (2024)
- Problem: move shards under a database serving over 5M QPS on 2,000+ shards (2023) without downtime.
- Decisions: MongoDB-Community-based service with Go proxies and chunk metadata. Snapshot bulk load, CDC catch-up, verify, switch traffic by version token in under 2 s, reverse replication for rollback.
- Trade-off: a large internal control plane.
- Lesson: make cutover shorter than a failover so client retries hide it.

**Uber: fulfillment rebuild** (2021)
- Problem: availability-first design (NoSQL, peer-to-peer coordination, best-effort sagas) allowed split-brain overwrites and capped pod size.
- Decisions: Google Cloud Spanner; entities as hierarchical state machines; multi-entity changes in one transaction; post-commit tasks stored in that same transaction (in effect an outbox).
- Trade-off: managed-database dependency; tasks run at least once, so handlers must be idempotent; about two years and 30+ teams.
- Lesson: use real transactions where sagas hide inconsistency.

**LMAX: matching-engine pattern** (2011, older)
- Decisions: one thread runs business logic in memory (about 6M orders/s); inputs are journaled and replicated first; snapshots speed recovery; replicas replay the same stream for fast failover.
- Trade-off: one core is the ceiling; logic must be deterministic and non-blocking.
- Lesson: sometimes one serialized writer beats distributed locking.

## Availability, peaks and blast radius

**Slack: cells** (2023)
- Problem: a June 2021 gray network failure in one availability zone hurt users despite multi-AZ design.
- Decisions: silo services per AZ; the Envoy edge drains one in 1% steps, aiming to move most traffic within 5 minutes. A human triggers it, because gray failures are hard to detect automatically.
- Trade-off: about 1.5 years of work and spare capacity in other zones.
- Lesson: build mitigations that work before the root cause is known.

**Slack: job queue** (2017)
- Problem: a Redis queue wedged when memory filled; 1.4B jobs on busy days, peak 33,000/s.
- Decisions: Kafka in front as durable buffer, rate-limited relay into Redis.
- Trade-off: two systems and added latency.
- Lesson: a log turns an outage into a backlog.

**Shopify: modular monolith** (2020)
- Problem: a 2.8M+ line Ruby codebase with tangled dependencies.
- Decisions: 37 components with Packwerk statically blocking boundary violations; split out services only for strong reasons such as card-data isolation.
- Trade-off: boundaries need tooling and discipline; deploys stay shared.
- Lesson: modularity and microservices are separate decisions.

**Shopify: pods and peak events** (2021-2026)
- Problem: Black Friday load and noisy tenants.
- Decisions: each pod has its own MySQL shard, Redis and Memcached; each shop lives in one pod. Ghostferry moves shops (copy, binlog tail, verify, brief write lock); simulated rebalancing cut a nearly 4x load spread to about 2x (2021). Months of production load tests, fault injection, game days, regional failovers (2025).
- Peaks: 284M edge requests/min (BFCM 2024); 13.1M edge requests/s over two CDNs, MySQL 71.2M QPS, Memcached 315M commands/s (BFCM 2026, single source).
- Trade-off: cross-pod queries are awkward; rebalancing is ongoing work.
- Lesson: rehearse failure, not only load.

**Cloudflare: global config** (2025)
- Problem: configuration read on every server; 3B+ keys/s.
- Decisions: Quicksilver keeps RocksDB locally with asynchronous tree replication; a redesign splits full replicas from hot-key proxy caches and keeps multiple versions for consistent reads.
- Trade-off: replication lag; caches add misses.
- Lesson from the 18 November 2025 outage: a database permission change doubled a generated feature file, the proxy exceeded a preallocated limit and panicked (main impact about 3 h, full recovery about 5h40m). Validate generated config like user input, stage it, keep kill switches, fail soft.

**Flash sales: Ticketmaster** (2022 event, figures unverified)
- Problem: about 1.5M fans invited, yet bots and uninvited visitors drove 3.5B requests.
- Suggested design (analysis, not Ticketmaster's architecture): authenticate before a waiting room, admit at the rate checkout absorbs, hold seats with expiry, one serialization point per seat, isolate each on-sale.
- Trade-off: users wait; the queue itself must survive the spike.

## Realtime, collaboration and media

**Figma: multiplayer** (2019)
- Problem: many users editing one design.
- Decisions: server-authoritative, one process per document, WebSockets, last-writer-wins per property by server arrival order, fractional indexing for child order.
- Trade-off: neither operational transformation nor a true CRDT, so it relies on the server; concurrent edits to one property drop one.
- Lesson: a central authority simplifies collaboration.

**Cloudflare: Durable Objects** (2020, 2024)
- Decisions: one single-threaded instance per ID with transactional storage, for rooms, documents, rate limiters. SQLite runs in the object's thread; log batches go to 5 followers, 3 must acknowledge; 30-day point-in-time recovery (2024).
- Trade-off: per-object throughput ceiling; no cross-object queries.
- Lesson: put state and compute together when the ownership key is natural.

**Discord: voice** (2018)
- Decisions: no peer-to-peer; signaling separated from a custom C++ selective forwarding unit; failed servers leave discovery and clients reconnect. 2.6M concurrent voice users, 850+ servers, 13 regions.
- Trade-off: pays for all media bandwidth.
- Lesson: keep media servers disposable.

**Netflix: live streaming** (2025 post)
- Problem: synchronized global demand with seconds of slack; about 65M concurrent streams for one 2024 fight.
- Decisions: two independent regional encode pipelines, origin picks the first non-defective segment; constant segment duration lets the CDN predict publish times and time 404 caching. A 2 s retry budget moved storage from S3 to Netflix's Cassandra-based key-value layer with chunked, hedged, idempotent writes and EVCache write-through (200 Gbps+).
- Trade-off: higher cost, accepted.
- Lesson: tight-latency blob serving can be a database problem; separate read and write paths.
- On demand (2016 description): caches inside ISPs are filled off-peak with predicted titles.

**Dropbox: Nucleus sync engine** (2020)
- Decisions: Rust rewrite, globally unique file IDs, atomic moves, one deterministic control thread, seeded simulation testing.
- Trade-off: a full rewrite, justified because the old data model could not express correctness.
- Lesson: design for testability.

**YouTube: transcoding** (2021)
- Problem: 500+ hours uploaded per minute, each needing many renditions.
- Decisions: custom transcoding chip plus fleet software; about 20-33x better compute efficiency than software on servers.
- Trade-off: hardware investment and less flexibility.
- Lesson: only extreme volume justifies it.

## Events, feeds, geo and launches

**LinkedIn: Northguard** (2025)
- Problem: Kafka metadata bottlenecks, heavy partitions, hard rebalancing at 32T+ records and 17 PB a day.
- Decisions: logs striped into replicated segments with sharded Raft metadata; a virtual-topic layer (Xinfra) migrates topics without client changes.
- Trade-off: building and migrating to a new log system.
- Lesson: the metadata plane limits log systems; client abstraction makes the engine replaceable.

**DoorDash: event pipeline** (2022)
- Decisions: Kafka plus Flink, hundreds of billions of events a day at 99.99% delivery; land in S3 before the warehouse; one pipeline per event type.
- Trade-off: more pipelines to operate.
- Lesson: warehouse or single-stream failures should not stall the rest.

**Feed ranking: Instagram, Pinterest, ByteDance** (2022-2023, thin sources, unverified)
- Instagram Explore retrieves with two-tower embeddings and approximate nearest neighbors, then ranks in stages. Pinterest combines long-term user embeddings with recent actions. ByteDance's Monolith trains online.
- Trade-off: freshness versus reliability and serving cost.
- Lesson: the feed is retrieval plus ranking, not only fan-out.

**Meta: Threads launch** (2023)
- Problem: 100M+ sign-ups in five days.
- Decisions: reused Instagram systems; ZippyDB resharded ahead for about 100x; TAO for posts; follow imports deferred through a rate-limited queue.
- Trade-off: bound to existing platforms' models.
- Lesson: shared infrastructure with headroom beats a bespoke launch build.

**Meta: WhatsApp** (2026)
- 3B+ users; about 160K lines of C++ media checking replaced by about 90K lines of Rust. Use it for memory safety, not as a scaling architecture.

**Uber: H3** (2018)
- Decisions: hexagonal hierarchical grid, 16 resolutions, 64-bit cell IDs, used for surge pricing and dispatch bucketing; neighbor distances are uniform.
- Trade-off: hexagons do not subdivide exactly into children.
- Lesson: turn geography into keys you can shard and aggregate.

**Prime Video: one monitoring tool** (2023)
- Problem: a Step Functions, Lambda and S3 pipeline hit a hard limit near 5% of target load.
- Decisions: run it in one process, passing frames in memory; cost fell over 90%. Scale by cloning with detector subsets.
- Trade-off: less independent scaling per step.
- Lesson: do not move high-volume data between services without need. This was one internal tool, not Prime Video's streaming stack.

## Changed since the 2017 primer

- "SQL does not scale" is wrong as a rule: large products run on pooled, replicated or sharded Postgres and MySQL.
- "Eventual consistency is the price of scale" is too strong: S3, DynamoDB (strong reads) and Docstore (per partition) offer strong guarantees.
- Microservices are not automatically the scaling answer.
- "Add a cache" now includes stampede protection, log-driven invalidation and measured consistency.
- Replicas plus a load balancer is not enough: cells, drains and control-plane safety matter.
- CDNs carry live video and sit inside ISPs, not only static assets.
- A durable log is the integration backbone, not just a background task queue. Kafka 4.0 dropped ZooKeeper (as of March 2025).
- The primer's older company references teach technique, not current architecture or numbers.

Additions to the primer's case studies (suggestions, not published designs):

| Primer case | Add |
|---|---|
| Pastebin / URL shortener | Strongly consistent object store, edge caching, rate limits, abuse screening |
| Twitter timeline and search | Retrieval and ranking stages, real-time features, durable log, hot-key coalescing |
| Web crawler | Log-based pipeline, per-host admission control, separate raw and processed storage |
| Mint | Idempotent imports, append-only ledger, CDC to analytics, data-quality checks |
| Social graph | Sharded graph store with cache tiers and measured consistency |
| Query cache | Leases or coalescing, CDC invalidation |
| Sales rank | Stream processing with batch recomputation, lakehouse storage |
| Scale to millions | Pooling and replicas before sharding, tenant shards or cells, reversible migrations, fault drills |

Newer prompts worth practising: live-event streaming, flash sale, collaborative editor, payments ledger, rate limiter, LLM product backend.

## Interview one-liners

- "I would stretch one primary with pooling, replicas and caching before sharding, and name the write ceiling."
- "Shard on the entity most queries stay inside, with many logical shards on few machines."
- "Migrate by backfill, catch-up, compare, then switch one unit at a time with a way back."
- "A cache needs a stampede plan: coalescing, a lock or a lease."
- "Mutating APIs take idempotency keys; clients back off with jitter."
- "Money goes in an append-only double-entry log; fix errors with new entries."
- "A cell is only useful if I can drain it."
- "One authority per document is simpler than CRDTs when a server is always there."
- "Config is code: validate, stage, kill switch."

## Volatile facts (verify before quoting)

| Fact | As of | Source URL |
|---|---|---|
| OpenAI: about 800M users, one primary, about 50 replicas | January 2026 | https://openai.com/index/scaling-postgresql/ |
| Shopify BFCM 2026 peaks (single source) | December 2026 | https://shopify.engineering/bfcm-war-room |
| Discord messages on ScyllaDB, 72 nodes | 2023 post | https://discord.com/blog/how-discord-stores-trillions-of-messages |
| WhatsApp 3B+ users | January 2026 | https://engineering.fb.com/2026/01/27/security/rust-at-scale-security-whatsapp/ |
| LinkedIn: thousands of topics moved to Northguard; rollout ongoing | June 2025 | https://www.linkedin.com/blog/engineering/infrastructure/introducing-northguard-and-xinfra |
| Kafka 4.0: no ZooKeeper, new rebalance protocol, share groups in early access | March 2025 | https://kafka.apache.org/blog/2025/03/18/apache-kafka-4.0.0-release-announcement/ |
| S3: conditional writes, single-AZ low-latency class, Iceberg tables | March 2025 | https://www.allthingsdistributed.com/2025/03/in-s3-simplicity-is-table-stakes.html |

## Sources

- https://openai.com/index/scaling-postgresql/
- https://www.figma.com/blog/how-figmas-databases-team-lived-to-tell-the-scale/
- https://www.figma.com/blog/how-figmas-multiplayer-technology-works/
- https://www.notion.com/blog/sharding-postgres-at-notion
- https://www.notion.com/blog/building-and-scaling-notions-data-lake
- https://slack.engineering/scaling-datastores-at-slack-with-vitess/
- https://slack.engineering/slacks-migration-to-a-cellular-architecture/
- https://slack.engineering/scaling-slacks-job-queue/
- https://blog.github.com/engineering/infrastructure/partitioning-githubs-relational-databases-scale/
- https://blog.github.com/engineering/infrastructure/upgrading-github-com-to-mysql-8-0/
- https://robinhood.com/newsroom/how-we-scaled-robinhoods-brokerage-system-for-greater-reliability/
- https://discord.com/blog/how-discord-stores-trillions-of-messages
- https://discord.com/blog/how-discord-indexes-billions-of-messages
- https://discord.com/blog/how-discord-handles-two-and-half-million-concurrent-voice-users-using-webrtc
- https://engineering.fb.com/2022/09/07/core-infra/taobench/
- https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf
- https://engineering.fb.com/2022/06/08/core-infra/cache-made-consistent/
- https://engineering.fb.com/2023/12/19/core-infra/how-meta-built-the-infrastructure-for-threads/
- https://engineering.fb.com/2026/01/27/security/rust-at-scale-security-whatsapp/
- https://engineering.fb.com/2023/08/09/ml-applications/scaling-instagram-explore-recommendations-system/
- https://cs.stanford.edu/~jure/pubs/pinnerformer-kdd22.pdf
- https://arxiv.org/abs/2209.07663
- https://www.usenix.org/system/files/atc22-elhemali.pdf
- https://aws.amazon.com/message/101925/
- https://www.allthingsdistributed.com/2021/04/s3-strong-consistency.html
- https://www.allthingsdistributed.com/2025/03/in-s3-simplicity-is-table-stakes.html
- https://www.uber.com/blog/schemaless-sql-database/
- https://www.uber.com/blog/migrating-from-dynamodb-to-ledgerstore/
- https://www.uber.com/blog/fulfillment-platform-rearchitecture/
- https://www.uber.com/blog/h3/
- https://airbnb.tech/infrastructure/building-a-next-generation-key-value-store-at-airbnb/
- https://dropbox.tech/infrastructure/inside-the-magic-pocket
- https://dropbox.tech/infrastructure/rewriting-the-heart-of-our-sync-engine
- https://stripe.com/blog/idempotency
- https://stripe.com/blog/rate-limiters
- https://stripe.dev/blog/ledger-stripe-system-for-tracking-and-validating-money-movement
- https://stripe.dev/blog/how-stripes-document-databases-supported-99.999-uptime-with-zero-downtime-data-migrations
- https://martinfowler.com/articles/lmax.html
- https://shopify.engineering/shopify-monolith
- https://shopify.engineering/mysql-database-shard-balancing-terabyte-scale
- https://shopify.engineering/bfcm-readiness-2025
- https://shopify.engineering/bfcm-war-room
- https://blog.cloudflare.com/quicksilver-v2-evolution-of-a-globally-distributed-key-value-store-part-1/
- https://blog.cloudflare.com/18-november-2025-outage/
- https://blog.cloudflare.com/introducing-workers-durable-objects/
- https://blog.cloudflare.com/sqlite-in-durable-objects/
- https://business.ticketmaster.com/press-release/taylor-swift-the-eras-tour-onsale-explained/
- https://netflixtechblog.com/netflix-live-origin-41f1b0ad5371
- https://about.netflix.com/en/news/how-netflix-works-with-isps-around-the-globe-to-deliver-a-great-viewing-experience
- https://blog.youtube/inside-youtube/new-era-video-infrastructure/
- https://www.linkedin.com/blog/engineering/infrastructure/introducing-northguard-and-xinfra
- https://kafka.apache.org/blog/2025/03/18/apache-kafka-4.0.0-release-announcement/
- https://doordash.engineering/2022/08/02/building-scalable-real-time-event-processing-with-kafka-and-flink/
- https://www.primevideotech.com/video-streaming/scaling-up-the-prime-video-audio-video-monitoring-service-and-reducing-costs-by-90
