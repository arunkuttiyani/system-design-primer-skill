# System design case studies

Last reviewed: December 2026.

Open this when asked to "design X": start from the closest case, keep its structure and numbers, then change the assumptions to fit.

Cases 1-8 are the primer's problems with its estimates and updated designs; 9-16 are compact additions. Designs are suggestions, not any company's published architecture. Rates are averages (2.5M s/month for 1-8) with **peak = 3x** unless stated. Capacity and price figures follow `estimation.md`.

Contents: [Pastebin](#1-design-pastebincom-or-bitly) · [Twitter](#2-design-the-twitter-timeline-and-search-or-facebook-feed-and-search) · [Crawler](#3-design-a-web-crawler) · [Mint](#4-design-mintcom) · [Social graph](#5-design-the-data-structures-for-a-social-network) · [Query cache](#6-design-a-key-value-cache-for-search-queries) · [Sales rank](#7-design-amazons-sales-rank-by-category) · [Millions of users](#8-design-a-system-that-scales-to-millions-of-users-on-aws) · [Compact designs 9-16](#9-rate-limiter) · [Patterns](#cross-cutting-patterns)

## Decision table

| Prompt | Start from | Hard part |
|---|---|---|
| URL shortener, paste, file link | 1 | Key generation, read caching |
| Feed, timeline, follow graph | 2, 12 | Fan-out skew |
| Crawler, search indexing | 3 | Politeness, dedup |
| Finance aggregation, data imports | 4 | Idempotent ingestion |
| Friends, degrees of separation | 5 | Multi-hop fan-out |
| Cache design | 6 | Stampedes, hot keys |
| Leaderboard, trending, analytics | 7 | Windows and freshness |
| "Scale this app" | 8 | Order of fixes |
| API protection | 9 | Atomic distributed counting |
| Messaging, alerts | 10, 11 | Ordering, delivery, bursts |
| YouTube, Netflix | 13 | Delivery bandwidth |
| Tickets, flash sale, hotel | 14 | Contention |
| Payments, wallet | 15 | Correctness |
| Uber, delivery dispatch | 16 | Moving points, double assignment |
| Chatbot, RAG, agents, recommendations | `ai-systems.md` | Tokens, GPUs, quality |

For every case: scope and assumptions, estimates, high-level design, deep dive, then bottlenecks. Benchmark, profile, fix the next bottleneck, repeat.

---

## 1. Design Pastebin.com (or Bit.ly)

Bit.ly stores a target URL instead of paste contents.

**Scope:** create a paste and get a short link, optional expiry; read by link; anonymous users; monthly visit counts, not realtime; high availability. Out: accounts, editing, custom links.

**Estimates:** 10M users; 10M writes and 100M reads/month = 4 writes/s and 40 reads/s (peak 12 and 120). 1.27 KB per paste = 12.7 GB/month; about 450 GB and 360M links in 3 years. Peak read traffic is about 150 KB/s. Assuming 1M distinct pastes read daily, caching 20% takes about 250 MB.

**Design:** client, CDN, load balancer, stateless API, cache, relational metadata, object storage for bodies, event stream to a warehouse.

- **Create:** `POST /api/v1/pastes` with an idempotency key. Rate limit, generate 7 random base62 characters, write the object, insert the row under a unique constraint, retry on conflict.
- **Read:** `GET /api/v1/pastes/{code}`: cache, else row, then object. Treat expired rows as gone.
- **Schema:** `pastes(code PK, object_key, created_at, expires_at)`.

With 62^7 = 3.5 x 10^12 codes and 360M used, a new random code collides about 1 time in 10,000 by the end. Rare, but certain to happen: the constraint is required.

**What changed:** truncated MD5(IP + timestamp) gives way to random codes with a uniqueness check; add edge caching, rate limits and abuse screening; the object store is now strongly consistent.

| Choice | Cost / failure mode | Alternative |
|---|---|---|
| Random code | Check and retry | Encoded counter: no collisions, but guessable and needs an allocator |
| Bodies in object storage | Second round trip; orphan objects if the insert fails | Store small bodies inline |
| Relational primary plus standby | Write ceiling; replica lag breaks read-after-create | Key-value store: scales easily, weaker ad hoc queries |
| Cache and CDN | Deleted pastes linger until purge or TTL | Database only, which this load permits |
| Expiry on read plus batch sweep | Dead data occupies storage for a while | Store TTL and object lifecycle rules |
| Asynchronous analytics | Delayed counts, deduplication needed | Counter column: hot rows |

Say it plainly: one database could serve this load. The extra pieces are for availability and latency.

---

## 2. Design the Twitter timeline and search (or Facebook feed and search)

**Scope:** post, home and user timelines, keyword search, notifications (case 11), high availability. Out: firehose, visibility rules.

**Estimates:** 100M active users; 500M posts/day = 6k/s (peak 18k); fan-out 10 = 60k deliveries/s; 100k timeline reads/s (peak 300k); 4k searches/s (peak 12k); 10 KB per post with media = 150 TB/month, 5.4 PB in 3 years. Caching 500 entries of 17 B for 100M users is 850 GB before replicas.

**Design:**
1. Media uploads go straight to object storage through a signed URL.
2. Write API stores the post (time-sortable 64-bit ID) and emits an event through an outbox or change capture.
3. Log consumers fan out, index and notify independently.
4. Timeline service reads cached IDs, merges posts from heavily followed authors (case 12), ranks, then fetches posts and authors from caches.
5. Search tokenizes and normalizes the query, scatter-gathers over a document-partitioned inverted index and merges top results.

API: `POST /api/v1/posts`, `GET /api/v1/home_timeline?cursor=`, `GET /api/v1/search?q=&cursor=`.

**What changed:** the synchronous call chain from the Write API becomes a durable log; push-only chronological feeds become hybrid fan-out plus retrieval and ranking; hot posts need request coalescing.

| Choice | Cost / failure mode | Alternative |
|---|---|---|
| Posts sharded by author | Prolific authors make hot shards | By post ID: user timeline scatters |
| Durable log | Consumer lag, replays, duplicates | Direct calls: coupled, lose work on failure |
| Hybrid fan-out | Two code paths and a threshold | Pure push or pure pull |
| IDs only in timeline cache | Extra multiget; cache loss forces rebuild | Copies of posts: edits and deletes are painful |
| Document-partitioned search | Every query hits all shards; tail latency | Term partitioning: hot terms, costly writes |
| Ranking stage | Latency, feature pipelines, harder debugging | Reverse chronological |

Replies can arrive before their parents; reorder at read time. Keep only active users' timelines and rebuild others on demand.

---

## 3. Design a web crawler

**Scope:** crawl a list of URLs, build a reverse index with titles and snippets, serve search; must terminate on link cycles. Out: ranking research, personalization.

**Estimates:** 1B links refreshed weekly = 4B fetches/month = 1.6k pages/s; at 500 KB that is 800 MB/s = 6.4 Gbps and 2 PB/month raw (about 500 TB at an assumed 4x compression). 100B searches/month = 40k/s. At an assumed 2 s per fetch, 3,200 are in flight; at one request per second per host, at least 1,600 hosts must be active.

**Design:**
1. A durable frontier partitioned by host, with priority queues in front and one politeness queue per host.
2. Fetchers cache DNS and `robots.txt`, use conditional requests, and write raw pages to object storage.
3. A log feeds parsers: extract links, normalize, check the seen set, enqueue new URLs.
4. Content hash finds exact duplicates, shingling or MinHash near ones.
5. Indexer builds immutable index segments; query service serves them with a result cache.

**What changed:** one Redis sorted set becomes a partitioned durable frontier with per-host admission; raw and processed data are stored separately so parsing can be replayed; batch URL dedup becomes continuous.

| Choice | Cost / failure mode | Alternative |
|---|---|---|
| Partition by host | Very large hosts become hot partitions | Global priority queue: politeness needs coordination |
| Bloom filter for seen URLs (about 1.2 GB for 1B at 1%) | False positives skip pages forever | Exact key-value set: larger, a lookup per link |
| Near-duplicate detection | Tuning; false merges | Exact hashes only |
| Raw pages in object storage | Per-request charges; pack pages into large files | Database: expensive at petabytes |
| Log between stages | Retention cost, lag | Direct pipeline: no replay |
| Adaptive recrawl interval | Needs change history | Fixed weekly |

Defend against crawler traps with depth, URL-length and per-host caps; cycles are stopped by the seen set.

---

## 4. Design Mint.com

**Scope:** link financial accounts, pull transactions daily, categorize (user can override), summarize monthly spend, recommend budgets, alert near or over budget.

**Estimates:** 10M users, 30M accounts, 50k sellers; 5B transactions and 500M reads/month = 2k writes/s (peak 6k) and 200 reads/s; 50 B each = 250 GB/month, 9 TB in 3 years (12-18 TB with 30-100% index overhead). If half of accounts sync daily, that is 174 syncs/s; at 10 s each, about 1,700 in flight.

**Design:**
1. Link accounts through the bank's token-based API or an aggregator; encrypt tokens; never keep bank passwords.
2. A scheduler enqueues syncs with jitter; workers cap concurrency per institution.
3. Save raw responses to object storage, then upsert on `(account_id, provider_txn_id)`.
4. Emit changes (outbox or change capture) to categorize, update monthly aggregates, trigger alerts and load a warehouse.
5. Reads use cached aggregates and recent transactions.

**Data:** `accounts`, `transactions` (partitioned by user), `budget_overrides`, `monthly_spending` (derived and rebuildable). Store a budget template per income tier and only each user's overrides, avoiding 100M rows. The seller-to-category dictionary is about 12 MB; learn new sellers from user overrides.

**What changed:** stored passwords give way to tokens; nightly MapReduce over logs gives way to incremental aggregates fed by change events; imports are idempotent. Batched, 2k rows/s is no longer frightening for one primary; storage growth and maintenance are.

| Choice | Cost / failure mode | Alternative |
|---|---|---|
| Queued syncs with per-bank limits | Backlogs; needs dead-letter handling | Sync on request: slow, fragile |
| Idempotent upsert | Providers may reissue pending items under new IDs | Fuzzy matching: false merges |
| Partition by user | Cross-user analysis moves to the warehouse | By month: easy archiving, scattered user reads |
| Incremental aggregates | Recategorizing must adjust totals; drift | SQL sum on read |
| Rules plus crowd categorization | Poisoned or ambiguous overrides | ML classifier: training and evaluation |
| Warehouse for history | Delay, second system | Keep all in the primary |

---

## 5. Design the data structures for a social network

**Scope:** show the shortest friend path between two people. The exercise assumes the graph exceeds one machine and excludes graph databases.

**Estimates:** 100M users x 50 friends = 5B adjacency entries; 1B searches/month = 400/s (peak 1.2k). At 8 B per entry the lists are only 40 GB, so say that today one large machine could hold them in memory; then continue with the exercise.

**Design:** adjacency lists keyed by `person_id`, hashed into logical shards, with a cache tier. A graph service runs **bidirectional BFS**, batching lookups per shard in parallel and stopping at a depth or time limit. API: `GET /api/v1/friend_path?from=&to=`.

Why bidirectional: to depth 4, one-sided search touches up to 6.4M nodes; two depth-2 searches touch about 5,100.

**What changed:** hand-built Person Servers and a Lookup Service become a sharded store with a cache layer and measured consistency, the shape of Meta's TAO.

| Choice | Cost / failure mode | Alternative |
|---|---|---|
| Hash sharding | Each hop fans out to many shards | Partition by community or region: locality, but skew and moves |
| Bidirectional BFS | Needs reverse edges (free if friendship is mutual) | One-sided BFS |
| Cache adjacency lists | Invalidation; unfriending must take effect quickly | Read the store directly |
| Precomputed friends-of-friends (about 2 TB) | Storage, staleness | Compute on demand |
| Depth and fan-out caps | Misses long paths; hubs need special handling | Run as an asynchronous job |
| No graph database | You write traversal code | Graph database: another system, hard to partition |

---

## 6. Design a key-value cache for search queries

**Scope:** serve cached results on a hit, compute and store on a miss, stay available.

**Estimates:** 10B queries/month = 4k/s (peak 12k). Entry 270 B; 2.7 TB/month if every query were unique and stored. Caching 10M popular entries is 2.7 GB raw, about 5 GB with assumed overhead: throughput and memory fit one primary with replicas.

**Design:** normalize the query, check a small in-process cache, then the shared cache, then the index and document services. One caller refills a miss while others wait.

**LRU internals:** a hash map from key to node plus a doubly linked list; `get` moves to the front, `set` evicts the tail when full; both O(1). Code is in `ood.md`.

**What changed:** hand-built LRU servers become a managed Valkey, Redis-compatible or Memcached tier; the design effort moves to stampedes, hot keys and invalidation.

| Choice | Cost / failure mode | Alternative |
|---|---|---|
| Cache-aside | Miss costs extra hops; fill races leave stale values | Read-through |
| TTL with jitter, soft and hard | Bounded staleness | Invalidate from change events: another pipeline |
| Consistent-hash sharding | Moves cause misses; one hot key still hot | Full copy per node: wastes memory |
| LRU or LFU | Scans flush LRU; LFU adapts slowly | W-TinyLFU: more complex |
| Request coalescing or leases | Followers share the leader's latency and errors | Nothing: stampede on expiry |
| In-process tier | Instances disagree | Shared cache only |

A cold cache sends 12k/s to the backend: warm new nodes, cap concurrency, shed the excess.

---

## 7. Design Amazon's sales rank by category

**Scope:** last week's most popular products per category, refreshed hourly; items may be in several categories.

**Estimates:** 10M products, 1,000 categories; 1B transactions/month = 400/s (peak 1.2k); 100B reads/month = 40k/s (peak 120k); 40 B per event = 40 GB/month, 1.44 TB in 3 years. Publishing the top 100 per category at 40 B each is only 4 MB.

**Design:** sales events go to a log and into object-store tables. An hourly warehouse query sums the trailing 7 days by category and product, takes the top K, and publishes a versioned snapshot that API servers hold in memory and a CDN caches. `GET /api/v1/popular?category_id=`.

If freshness must be minutes, add a stream processor: partition by product, event-time hourly buckets, 168 per window. Worst case is about 1.7B cells, 27 GB at an assumed 16 B.

**What changed:** the two-step MapReduce and distributed sort become one SQL job; the `sales_rank` table read per request becomes a published snapshot.

| Choice | Cost / failure mode | Alternative |
|---|---|---|
| Hourly batch SQL | Up to an hour stale; scan cost | Stream processing: state, late data, replays |
| Log ingestion | Duplicates; dedupe by order line | Query the sales database: loads the OLTP system |
| Immutable raw events | Storage grows; returns need correction events | Update counters in place: no recompute |
| Snapshot in memory and CDN | Staleness until TTL; bad snapshot spreads, so validate it | Database or shared cache per read |
| Exact counts | Larger state | Count-Min with top-K: approximate |

---

## 8. Design a system that scales to millions of users on AWS

The template for **iterative scaling**: load test, profile, fix, repeat. AWS is optional.

**Estimates:** 10M users; 1B writes and 100B reads/month = 400 writes/s (peak 1.2k) and 40k reads/s (peak 120k); 1 KB per write = 1 TB/month, 36 TB in 3 years. Responses total 100 TB/month, about $7.8k at list egress (December 2026, unverified tiers). With 95% cache hits the database sees 2k reads/s (6k at peak).

| Stage and trigger | Change | Cost | Alternative |
|---|---|---|---|
| Start | Managed platform or one server plus managed database; object storage, CDN; infrastructure as code, backups | Shared fate | One hand-run box: cheap, more toil |
| Restarts or failures hurt | Load balancer, 2+ stateless instances across zones, database standby | Idle capacity | Larger server: ceiling, no redundancy |
| Reads dominate | Fix queries; pool connections; cache; read replicas | Invalidation, replica lag | Bigger database |
| Slow work blocks requests | Queues and workers | Duplicates, delay | Synchronous calls |
| Daily peaks | Autoscaling on saturation | Lags spikes | Fixed headroom |
| Data and writes grow | Split by domain, partition, archive old rows; move key-access data to a key-value store | Lost joins and transactions | Keep scaling one primary |
| One writer or failure domain limits | Shards by user or tenant, cells | Router, resharding, cross-shard work | Distributed SQL: commit latency |

36 TB is about $9k/month in DynamoDB (December 2026), or $8.6k as three block-storage copies before compute.

**What changed:** sessions leave the web tier from day one; sharding comes late (OpenAI reported one Postgres primary with about 50 replicas in 2026); add SLOs, safe deploys and cells. See `architecture.md` and `reliability.md`.

---

## 9. Rate limiter

**Estimates:** assume 1M active clients, 100 requests/min each allowed, 100k requests/s peak overall. At 100 B per key, state is 100 MB. 100k ops/s is near one shard's planning ceiling, so run 2-3 shards with replicas.

**Flow:** the gateway runs an atomic token-bucket script keyed by `(tenant, route)`; allow, or return 429 with `Retry-After`.

**What changed:** not a primer problem; current answers layer limits: edge, per-tenant quota, concurrency cap, load shedder.

| Choice | Cost / failure mode | Alternative |
|---|---|---|
| Token bucket | Bursts reach backends | Sliding-window counter: approximate; fixed window: 2x boundary burst |
| Central atomic store | Network hop; hot keys; outage | Local buckets with sync: fast, overshoots |
| Fail open | Unprotected during outage | Fail closed for login or costly calls |
| Limit at gateway | Blind to request cost | In-service, cost-weighted limits |

---

## 10. Chat messaging

**Estimates** (`estimation.md` example 2): 50M DAU, 23k messages/s (peak 69k), 139k peak deliveries/s, 10M connections on about 143 gateways, 333k heartbeats/s, 263 TB/year of compressed text across 3 copies, 600 TB/month of images.

**Flow:**
1. Client sends over WebSocket with its own message ID.
2. The chat service for that conversation assigns the next sequence number, deduplicates, persists, then acknowledges.
3. An event goes to the log; delivery workers find recipients' gateways in a session registry; offline devices get a push.
4. On reconnect the client fetches everything after its last sequence number.

**Data:** messages keyed by `(conversation_id, time_bucket)`, sorted by sequence. Small groups update per-member inboxes; very large channels are read on demand.

**What changed:** the primer's chat is only a class design; production needs delivery semantics, gap recovery and hot-channel protection. Discord coalesces reads and buckets partitions by time.

| Choice | Cost / failure mode | Alternative |
|---|---|---|
| WebSocket gateways | Stateful; reconnect storms on deploys | Long polling: more overhead |
| Per-conversation sequencer | Hot conversation limits throughput | Timestamps: skew misorders |
| Wide-column store | Query-first modeling, compaction | Sharded SQL: simpler to a point |
| At-least-once plus message ID | Dedup state | At-most-once: lost messages |
| TTL presence | Stale briefly; heartbeat load | Connection events only: miss silent drops |
| End-to-end encryption (if required) | No server search or content moderation | Encryption in transit and at rest |

---

## 11. Notification system

**Estimates:** assume 10M DAU x 5/day = 50M/day = 580/s (peak 1.7k). A campaign to 10M users in 10 minutes is 16.7k/s; at 200 ms per provider call, 3,300 calls are in flight.

**Flow:** producers call one API with an idempotency key; store the request and an outbox row; a router applies preferences, quiet hours and dedup; per-channel, per-priority queues feed senders for mobile push, email and SMS; record results and prune dead device tokens.

**What changed:** a single "notification queue" becomes an isolated pipeline per channel and priority, with idempotent sends.

| Choice | Cost / failure mode | Alternative |
|---|---|---|
| Separate priority queues | More to run | One queue: campaigns delay login codes |
| Outbox | Relay lag | Dual write: lost or phantom sends |
| Retries with backoff, then dead-letter | Possible duplicates after provider timeouts | No retry: silent loss |
| Per-user frequency caps | Suppresses wanted messages | Unlimited: users opt out |
| Second SMS or email provider | Integration and behavior differences | One provider: shared fate |

Provider acceptance is not delivery; track receipts where offered.

---

## 12. News feed hybrid fan-out

**Estimates** (case 2): 6k posts/s, 60k deliveries/s. One post to 10M followers, with an assumed 180k/s capacity and 60k/s in normal use, takes 83 s to drain. So do not push it.

**Write:** store the post; if the author is under the follower threshold, workers add its ID to active followers' timelines; otherwise add it only to the author's recent list.

**Read:** merge the precomputed timeline with recent lists of followed large accounts, filter deleted, blocked and unfollowed, rank, return a cursor.

**What changed:** chronological push becomes hybrid candidate gathering followed by ranking, possibly with recommended posts (`ai-systems.md`).

| Choice | Cost / failure mode | Alternative |
|---|---|---|
| Push for most authors | Wasted writes for idle followers | Pull all: slow reads |
| Pull for large accounts | Read-time merge; hot author keys (coalesce) | Push with priority lanes |
| Threshold from measured write capacity | Needs tuning; authors crossing it | Fixed constant |
| Cap about 500 entries, active users only (30 days) | Rebuild latency on return; shallow scroll | Keep everything |
| Filter at read | Extra work per request | Remove from every timeline: slow, racy |

---

## 13. Video streaming

**Estimates** (`estimation.md` example 4): 1M peak viewers at 5 Mbps = 5 Tbps; 21.6 PB/day; about 90 edge servers at 100 Gbps; 250k segment requests/s; origin 100 Gbps at 98% hits; 135 TB per codec for 10,000 hours.

**Flow:** multipart upload to object storage; a queue drives parallel chunk transcoding into a bitrate ladder; package HLS or DASH segments and manifests; the player picks bitrate per segment from the CDN. A metadata service handles catalog and entitlement.

**What changed:** adaptive segments and CDN placement are the design. Netflix places caches inside ISPs; live adds redundant encoders and an origin that picks a good segment.

| Choice | Cost / failure mode | Alternative |
|---|---|---|
| Pre-transcode full ladder | Compute and storage for unwatched titles | Transcode rare titles on demand: first-play delay |
| Chunked parallel transcoding | Orchestration; chunk-boundary artifacts | One job per file: slow, restarts fully |
| Short segments (4 s) | More requests | Longer: slower adaptation and start-up |
| Commercial CDN | Per-GB cost, vendor limits | Own edge: only at very large scale |
| Newer codecs | Encode cost, device support | H.264 everywhere: more bits |
| Signed URLs | Token handling at edge | Public URLs: hotlinking |

---

## 14. Ticket booking

**Estimates:** assume 50k seats, 1M fans in minutes, 2.5 seats/order = 20k orders. Queue-status polls every 10 s = 100k req/s, served at the edge. Admitting 200/s with half buying sells out in about 200 s. A 3-minute checkout would hold 36k people wanting 90k seats, so tie admission to remaining inventory.

**Flow:** authenticate, waiting room issues admission tokens, seat map from a cache, hold, pay, confirm.

```sql
UPDATE seat SET status='held', order_id=:o, hold_until=now()+interval '8 min'
WHERE event_id=:e AND seat_id=:s
  AND (status='free' OR (status='held' AND hold_until < now()));
```

One row updated means success. All seats of an order are held in one transaction.

**What changed:** admission control and bot defence matter as much as inventory; Ticketmaster's 2022 on-sale drew 3.5B requests (unverified).

| Choice | Cost / failure mode | Alternative |
|---|---|---|
| Waiting room | Users wait; it must survive the spike | Reject with 429: unfair, retry storms |
| Conditional update in one database | Hot event shard | Cache lock: needs fencing at the database anyway |
| Expiring holds | Abandoned seats idle for minutes | Sell on payment: failures after checkout |
| Cached seat map | Picks that fail | Live reads: overload |
| Shard by event | One huge event stays on one shard | Shard by section: cross-shard orders |

Payment can succeed after a hold expires: recheck before confirming, otherwise refund.

---

## 15. Payment ledger

**Estimates:** assume 10M payments/day = 116/s (3x: 350; size for 10x sales: 1.2k). Four entries of 200 B each = 40M entries and 8 GB/day, 2.9 TB/year raw, 3.8-5.8 TB with indexes.

**Flow:**
1. `POST /payments` with an idempotency key; insert the payment as `created`.
2. Outside any transaction, call the processor with its own idempotency key.
3. On response or verified webhook, in one transaction: advance state, append balanced entries, write an outbox event.
4. Unknown outcome: query the processor; never guess.
5. Reconcile against processor and bank files.

**Data:** `payments(id, idempotency_key UNIQUE, state)`, `entries(txn_id, account_id, amount_minor, currency)`; each transaction sums to zero per currency.

**What changed:** mutable balances give way to append-only double entry with corrections by reversing entries (Stripe's Ledger is one example).

| Choice | Cost / failure mode | Alternative |
|---|---|---|
| Relational, serializable or row locks | Write ceiling, retries | Distributed SQL: latency |
| Append-only entries | Growth; archiving | Update balances in place: no audit |
| Balance updated in same transaction | Hot account contention; split into sub-accounts | Derive on read with snapshots |
| Outbox | Consumers see duplicates | Dual write: divergence |
| Saga to external processor | Intermediate states visible | 2PC: processors do not offer it |
| Reconciliation | Detects after the fact; needs an owner | Trust webhooks: silent loss |

---

## 16. Ride matching

**Estimates:** assume 1M online drivers reporting every 4 s = 250k updates/s; 20M trips/day = 230/s (peak 700). Live positions at 100 B are 100 MB; history is 25 MB/s, 2.2 TB/day. At 100-200k ops/s per shard and 50% load, use 3-5 shards.

**Flow:**
1. Driver gateway writes the position into an in-memory index keyed by grid cell (H3, S2 or geohash); history goes to a log.
2. A request searches the rider's cell and neighbors, filters, and ranks by road ETA.
3. Reserve a driver with compare-and-set `available -> offered` plus expiry.
4. On accept, a trip state machine in a transactional store takes over.

**What changed:** not a primer problem. Hexagonal cells (Uber H3) replace plain quadtrees in many answers; Uber moved fulfillment to Spanner for transactional state.

| Choice | Cost / failure mode | Alternative |
|---|---|---|
| In-memory geo index | Lost on crash; rebuilds from next pings | Database per ping: too many writes |
| Cell sharding | Downtown and stadium hot cells; split finer | Shard by driver: every search scatters |
| Greedy one-by-one offers | Locally optimal, slower on declines | Batched matching: added wait |
| Compare-and-set reservation | Retries under contention | Distributed lock: leases can lapse |
| Regional deployment | Border trips need handoff | One global index: latency, blast radius |

---

## AI designs

For a ChatGPT-style assistant, enterprise RAG chatbot, AI coding agent or recommendation system, use the outlines and capacity math in `ai-systems.md`.

---

## Cross-cutting patterns

Reach for these first, and name the cost.

| Pattern | Seen in | Cost |
|---|---|---|
| Blobs in object storage, metadata in a database | 1, 2, 3, 13 | Two writes to keep consistent |
| Cache-aside with stampede protection | 1, 2, 6, 8 | Staleness |
| Durable log between services | 2, 3, 7, 10 | Lag, duplicates |
| Idempotency keys and upserts | 4, 10, 11, 15 | Dedup storage |
| Outbox or change capture | 2, 4, 11, 15 | Relay to operate |
| Hybrid fan-out | 2, 12 | Two paths |
| Precompute and publish | 4, 5, 7 | Freshness, rebuild logic |
| Atomic conditional write | 1, 14, 16 | Contention on hot rows |
| Partition on the main access key | all | Hot keys, cross-shard queries |
| Admission control and shedding | 9, 14 | Rejects valid requests |

Further depth: `building-blocks.md`, `data.md`, `messaging.md`, `networking-caching-apis.md`, `security.md`, `real-world.md`.

## Changed since the 2017 primer

- Peaks, failure modes, idempotency and cost are expected, not extras.
- A durable log replaces many direct calls and task-only queues.
- MapReduce answers become warehouse SQL or stream processing.
- Sharding is delayed and uses logical shards; managed key-value and distributed SQL are options.
- Caching includes coalescing, leases and measured consistency.
- Cells, rate limiting and load shedding join load balancers and replicas.
- Interviews now ask for booking, ledger, dispatch, streaming and AI systems.

## Interview one-liners

- "Here is the simplest version; here is the number that breaks it."
- "Push for the many, pull for the famous."
- "A unique constraint is my lock."
- "The socket is a hint; the sequence number is the truth."
- "Money is append-only and sums to zero."
- "Admit buyers at the rate inventory and checkout can absorb."
- "Do not write every GPS ping to disk synchronously."
- "Hourly freshness means a batch job, not a stream cluster."

## Volatile facts (verify before quoting)

Capacity limits and prices are in `estimation.md`.

| Fact | As of | Source URL |
|---|---|---|
| OpenAI: one Postgres primary, about 50 replicas | Jan 2026 | https://openai.com/index/scaling-postgresql/ |
| Discord: messages partitioned by channel and time bucket, on ScyllaDB | 2023 post | https://discord.com/blog/how-discord-stores-trillions-of-messages |
| Meta TAO over 10B requests/s | 2022 | https://engineering.fb.com/2022/09/07/core-infra/taobench/ |
| S3 strongly consistent, with conditional writes | Mar 2025 | https://www.allthingsdistributed.com/2025/03/in-s3-simplicity-is-table-stakes.html |
| Netflix live origin with redundant encode pipelines | Dec 2025 | https://netflixtechblog.com/netflix-live-origin-41f1b0ad5371 |
| Stripe Ledger: immutable double-entry log | Feb 2024 | https://stripe.dev/blog/ledger-stripe-system-for-tracking-and-validating-money-movement |
| Uber fulfillment on Spanner | Jul 2021 | https://www.uber.com/blog/fulfillment-platform-rearchitecture/ |
| Ticketmaster: 3.5B requests (unverified) | 2022 | https://business.ticketmaster.com/press-release/taylor-swift-the-eras-tour-onsale-explained/ |
| Internet egress tiers $0.09 down to $0.05/GB (unverified) | Dec 2026 | https://egresscost.com/aws/s3-egress-pricing |

## Sources

- https://github.com/donnemartin/system-design-primer
- https://openai.com/index/scaling-postgresql/
- https://discord.com/blog/how-discord-stores-trillions-of-messages
- https://engineering.fb.com/2022/09/07/core-infra/taobench/
- https://engineering.fb.com/2022/06/08/core-infra/cache-made-consistent/
- https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf
- https://www.allthingsdistributed.com/2025/03/in-s3-simplicity-is-table-stakes.html
- https://netflixtechblog.com/netflix-live-origin-41f1b0ad5371
- https://about.netflix.com/en/news/how-netflix-works-with-isps-around-the-globe-to-deliver-a-great-viewing-experience
- https://stripe.com/blog/idempotency
- https://stripe.com/blog/rate-limiters
- https://stripe.dev/blog/ledger-stripe-system-for-tracking-and-validating-money-movement
- https://www.uber.com/blog/fulfillment-platform-rearchitecture/
- https://www.uber.com/blog/h3/
- https://business.ticketmaster.com/press-release/taylor-swift-the-eras-tour-onsale-explained/
- https://egresscost.com/aws/s3-egress-pricing
