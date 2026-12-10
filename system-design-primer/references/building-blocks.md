# Distributed building blocks and algorithms

Last reviewed: December 2026.

Open this when a design or review depends on the algorithm inside a box.

## Decision table

| Need | Default | Choose otherwise when |
|---|---|---|
| Spread keys over changing nodes | Ring + virtual nodes | Numbered shards: jump. Few nodes: rendezvous. L4 balancer: Maglev |
| Leader, config | etcd, ZooKeeper, Consul | A database lease row suffices |
| Correctness exclusion | Version check at resource | Efficiency only: TTL lock |
| Cross-service change | Saga + outbox | One database: local ACID |
| Ordering | Sequence or log offset | Causality across nodes: logical clocks |
| Unique IDs | UUIDv7 | Must be 64-bit: Snowflake |
| Conflicting edits | Server-ordered writes | Offline/P2P: CRDT |
| Approximate answers | Sketches | Billing: exact recompute |
| Storage engine | B-tree | Heavy ingest: LSM |
| Large computation | Batch | Seconds freshness: stream |

## Which algorithm for which problem

| Problem | Reach for | Watch |
|---|---|---|
| URL shortener | ID scheme, hash partitions, cache | Collisions, guessability |
| KV store | Ring, quorums, hints, Merkle, gossip | Hot keys, LWW |
| Rate limiter | Token bucket, sliding counter | Sync, fail-open/closed |
| Chat | Per-conversation sequence, dedup | Ordering, offline sync |
| News feed | Hybrid fan-out on write/read | Celebrity skew |
| Search, typeahead | Inverted index or trie, BM25, top-K | Tail latency |
| Crawler | Frontier queues, Bloom, hash by host | Politeness, traps |
| Ad clicks, metrics | Windows, watermarks, HLL, Count-Min, t-digest | Late data |
| Nearby, ride-hailing | Geohash/S2/H3, compare-and-set on assign | Cell edges |
| Collaborative editor | OT or CRDT, op log + snapshots | Metadata growth |
| Lock, scheduler | Consensus lease + fencing | Process pauses |
| Payments, booking | Idempotency keys, ledger, ACID or saga | Reconciliation |
| Distributed database | Partitions, Raft per shard, MVCC, 2PC | Cross-shard cost |
| Gateway | Maglev/ring, two choices, retry budget | Retry storms |
| Service discovery | SWIM or ephemeral keys | Flapping |

## Partitioning and consistent hashing

`hash(key) % N` remaps about N/(N+1) of keys when adding a node (10 to 11 moves 91%). Consistent hashing moves about 1/(N+1), onto the new node.

| Method | How | Cost |
|---|---|---|
| Ring | Key goes to next node clockwise; O(log N) | Uneven with one token per node |
| Virtual nodes | Many positions per node, weighted by count; failure load spreads | More neighbors and metadata, slower maintenance |
| Bounded loads | Cap servers at ceil((1+eps) x average); overflow continues clockwise | Movement grows roughly as 1/eps^2; weaker affinity |
| Jump hash | No table, very even | Buckets 0..N-1; grow or shrink only at the end |
| Rendezvous (HRW) | Highest hash(key, node) wins; top-k for replicas | O(N) lookup unless hierarchical |
| Maglev | Nodes fill a prime-sized table by slot permutation; one-index lookup | Table rebuild; moves more keys than a ring |

- Simulated, 10 nodes: the busiest owns about 2.5x the mean with 1 token each, 1.5x with 10, 1.15x with 100, 1.05x with 1,000.
- Bounded loads: 1,000 requests, 10 servers, eps=0.25 caps each at 125.
- Weighted rendezvous: score = -weight / ln(h), h in (0,1).
- Maglev slot j is `(offset + j*skip) mod M`; nodes claim free slots in turn, so equal-weight counts differ by at most one (within 1% if M >= 100 x N). Pair with connection tracking.

```python
def jump_hash(key: int, buckets: int) -> int:   # key: 64-bit hash
    b, j = -1, 0
    while j < buckets:
        b = j
        key = (key * 2862933555777941757 + 1) % 2**64
        j = int((b + 1) * (2**31 / ((key >> 33) + 1)))
    return b
```

**Practice:** many fixed logical partitions mapped to nodes; move whole partitions. Cost: partition count is hard to change.

**No hash fixes one hot key:** cache, replicate or salt it (salted reads gather every piece). Throttle rebalancing. Range partitioning keeps scans cheap but hot-spots on sequential keys.

## Replication, quorums, anti-entropy

| Topology | Strength | Cost |
|---|---|---|
| Single leader | Simple ordering | Failover can lose async writes or split brain |
| Multi-leader | Local writes per region | Conflict resolution |
| Leaderless | Writable without failover | Weaker guarantees, repair machinery |

**Quorums:** N replicas, W write acks, R read replies.

- `R+W > N`: every read set meets every completed write set (typical: N=3, W=2, R=2).
- `W > N/2`: no two disjoint write quorums.
- Writes survive N-W replicas down, reads N-R. Latency follows the W-th or R-th fastest.
- At 99% independent node availability, a majority is up 99.97% of the time with 3 nodes, 99.999% with 5. Correlated failures do worse.

**Overlap is not linearizability:** sloppy quorums (stand-in nodes) can break overlap; last-write-wins (LWW) plus clock skew silently drops writes; a write that missed W may surface later; restoring an old replica breaks the count. Compare-and-set needs a consensus path.

**Repair:**
- **Hinted handoff:** a stand-in holds a write and forwards it. Best effort; hints expire.
- **Read repair:** fixes stale replicas seen by reads; misses cold data.
- **Merkle trees:** compare hashes, descend only into differing subtrees. Costs disk and CPU.
- **Tombstones** must outlive the longest repair gap or deleted data resurrects; they slow scans.

The 2007 Dynamo paper (hashing ring, sloppy quorum, vector clocks, Merkle, gossip) is not DynamoDB, which uses a Multi-Paxos group per partition (unverified).

## Consensus and leader election

Replicas agree on one ordered log while a majority lives. F crashes need 2F+1 voters: 3 tolerate 1, 5 tolerate 2, 7 tolerate 3; even sizes add nothing. FLP: asynchronous deterministic consensus cannot guarantee termination, so protocols are always safe and live only under reasonable timing.

- **Multi-Paxos:** a stable leader skips the prepare phase. Cost: many details left to implementers.
- **Raft:** randomized timeouts start elections; only an up-to-date log can win; current-term entries commit on majority storage. Used by etcd, Consul, CockroachDB, TiKV, Kafka KRaft.

**Costs:** a majority round trip per commit (painful across regions), leader-bound throughput, no writes without quorum. No Byzantine tolerance.

**Failure modes:** disk stalls mimicking leader death, election churn, stale follower or leader-lease reads, oversized state. A 2+1 split over two zones dies with the larger zone; use three.

**Rules:** don't implement it; keep it on the control plane or run one group per shard.

**Lease election:** a row in a strongly consistent store, renewed by heartbeat. Use elapsed time, not synchronized wall clocks; renew from the working thread; check remaining lease before side effects. Two leaders remain possible, so fence or make work idempotent. Sharding or optimistic locking often removes the need for a global leader.

## Locks, leases, fencing tokens

**Efficiency** locks (avoid duplicate work) tolerate a rare double holder; **correctness** locks do not. A lease alone is unsafe: a holder can pause (GC, swap, VM stall) past expiry, wake and write, even if it checked expiry first.

**Fencing token:** each grant returns a larger number; the resource rejects older ones, atomically with the write:

```sql
UPDATE doc SET body = :body, fence = :token
WHERE id = :id AND fence <= :token;   -- 0 rows: stale
```

A gets 33 and pauses; B gets 34 and writes; A's late write is refused. ZooKeeper zxid or etcd revision can serve. Cost: the resource must cooperate.

- **Redis `SET key v NX PX ttl`** (release only if value matches): cheap efficiency lock; failover can lose it.
- **Redlock** (majority of independent masters; validity = TTL - elapsed - drift): disputed. Kleppmann: depends on bounded delay and clocks, issues no fencing token. Antirez: bounded drift suffices. Don't rely on it alone.
- **etcd/ZooKeeper lease:** stronger, still needs fencing.
- **No lock:** idempotency, compare-and-set on a version, single writer per partition, row locks.

## Distributed transactions

| Technique | How | Cost |
|---|---|---|
| 2PC | Prepare/vote, then coordinator decides | Yes-voters block until told; replicate participants with consensus |
| 3PC | Extra pre-commit to avoid blocking | Assumes bounded delay; unsafe under partitions |
| Saga | Local transactions + compensations; choreographed or orchestrated | No isolation; compensation is hard |
| Percolator | Snapshot isolation over atomic rows; committing a "primary" lock is the commit point | Round trips, lock cleanup, critical timestamp service |
| Calvin | Order first, execute deterministically | Read/write sets up front; no interactive transactions |
| Spanner | 2PC over consensus groups, TrueTime | Commit wait, bounded clocks |

- **Saga:** irreversible steps last; register compensation before its action; compensations idempotent and safe if the action never ran. Publish events via **transactional outbox** (same local transaction, relayed later; duplicates possible).
- **MVCC:** readers don't block writers; costs version cleanup.
- **Optimistic concurrency:** `WHERE version = :seen`; retry storms under contention.
- **Snapshot isolation** allows write skew (two doctors each see two on call, both sign off). Use serializable (retry aborts) or lock rows.

Best: a shard key that keeps the transaction on one shard.

## Idempotency and exactly-once effects

Delivery is at-most-once or at-least-once; retries plus deduplication give exactly-once **effects**.

- Client sends one key per logical operation. Server records key, parameter hash and mutation in one transaction; retries get the stored result; reused key with new parameters is rejected.
- Consumers record the message ID with the effect, or use natural upserts.
- Costs: dedup storage; retries after key expiry reapply; external side effects need the provider's key.

## Clocks and ordering

| Clock | Gives | Limit |
|---|---|---|
| Wall (NTP) | Human time, TTLs | Skews, jumps |
| Lamport | `c+=1`; on receive `max(c,msg)+1`. A before B implies L(A)<L(B) | No concurrency detection |
| Vector | Concurrency: {A:2,B:1} vs {A:1,B:2} | Metadata, siblings to merge |
| Hybrid logical (HLC) | (wall, counter): causal, near real time | Needs skew bound |
| TrueTime interval | Bounded uncertainty | Special infrastructure |

- **Spanner** waits until the commit timestamp is surely past (external consistency, lock-free snapshot reads). Illustratively, +/-4 ms uncertainty means about 8 ms wait.
- **CockroachDB:** HLC plus maximum offset; uncertain reads restart higher. Serializable, not strictly serializable.

## Unique IDs

Ask: coordination-free? sortable? 64 or 128 bits? may creation time or volume leak?

| Scheme | Layout | Cost |
|---|---|---|
| Snowflake | 41-bit ms (69 years), 10-bit machine, 12-bit sequence | Assign 1,024 worker IDs; 4,096/ms each; refuse on clock rollback |
| UUIDv4 | 122 random bits | Poor B-tree locality |
| UUIDv7 (RFC 9562) | 48-bit ms + 74 random/counter | Leaks time; not a secret; in-ms order needs counter |
| ULID | 48-bit ms + 80 random; 26 chars | Not IETF |
| KSUID | 32-bit s + 128 random; 27 chars | 160 bits |
| Ticket server | Auto-increment; two servers, odd/even | Round trips; leaks volume |
| Instagram-style | 41-bit ms, 13-bit shard, 10-bit sequence (unverified) | 1,024/ms/shard; shard baked in |

Collisions, p ~ 1 - exp(-n^2/2N):
- UUIDv4: 1e-9 chance at 1.0e14 IDs; 50% at 2.7e18.
- A million IDs in one ms: 2.6e-11 for UUIDv7 (74 random bits), 4e-13 for ULID (random mode).
- 62 random bits hit 1e-9 at only 96,000 IDs.
- 7 random base62 characters: 3.5e12 codes, but 50% chance of some collision after 2.2 million. Enforce uniqueness and retry, or encode a counter.

## Membership and failure detection

Dead and slow look alike: timeouts trade detection speed for false positives.

- **Gossip:** random peer exchange, about O(log N) rounds. Eventually consistent; not for agreement.
- **SWIM:** ping one member; if silent, ask k others; mark *suspect* before *dead* so it can refute; piggyback updates. HashiCorp memberlist adds Lifeguard for slow observers.
- **Phi accrual:** suspicion level from heartbeat history. Higher threshold: fewer false positives, slower detection.
- **Ephemeral keys in a registry:** consistent view, but a dependency and heartbeat sink.

Failure modes: flapping triggers rebalance storms; partitions split views; "gray" slow nodes pass heartbeats, so eject on latency.

## CRDTs and operational transformation

**CRDT:** commutative, associative, idempotent merge, so replicas converge without coordination.
- G-counter: per-replica slots, merge by max: {a:3,b:1} + {a:2,b:4} = {a:3,b:4}, value 7.
- Others: PN-counter, OR-set (add wins), LWW register, text sequences (Yjs).
- Costs: tombstones, metadata, odd merges; cannot enforce unique names or non-negative balances.

**OT:** rewrite operations against concurrent ones. On "abc", one user inserts X at 0 while another deletes index 2; transformed, the delete hits index 3 and both get "Xab". Cost: notoriously hard to implement; a central server simplifies it.

**Pick:** rich text with a server, OT (Google Docs) or sequence CRDT; offline/P2P, CRDT; design tools, per-property LWW in server order (Figma, CRDT-inspired), where same-property edits overwrite.

## Probabilistic structures

| Structure | Answers | Error | Cost |
|---|---|---|---|
| Bloom | Membership | False positives only | 9.6 bits/item, 7 hashes for 1% (1e9 items: 1.2 GB); no delete |
| Cuckoo | Membership + delete | False positives | Insert can fail when full |
| HyperLogLog | Distinct count | 1.04/sqrt(m); 0.81% at m=16,384 (12 KB) | No membership |
| Count-Min | Frequency | Over by <= eps x total, probability 1-delta | w=ceil(e/eps), d=ceil(ln 1/delta); eps=.001, delta=.01 is 2,719 x 5; poor for rare items |
| Space-Saving | Heavy hitters | Over by <= total/m | m counters; new item replaces minimum, starts at min+1 |
| t-digest | Percentiles | Tight tails | No strict bound |
| Reservoir | Uniform sample | Sampling | Misses rare events |

Sketches merge across shards given identical parameters. Never average percentiles. A crawler's Bloom false positive skips a page.

## Indexes

### B-tree vs LSM

- **B-tree** (Postgres, InnoDB): in-place pages plus write-ahead log; predictable reads. Cost: random writes, fragmentation.
- **LSM** (RocksDB, Cassandra, HBase): log + memtable, flushed to immutable sorted files, compacted. Fast writes; Bloom filters skip files. Cost: write amplification (leveled often above 10), multi-file reads, compaction stalls, tombstone-heavy scans.
- **Leveled** compaction limits space and read cost; **universal/tiered** writes less.
- Secondary indexes tax writes. Across shards, local indexes scatter reads; global ones distribute writes.

### Geospatial

Map points to cells, query covering and neighbor cells, filter by exact distance.

| Index | Idea | Cost |
|---|---|---|
| Geohash | Base32 Z-order; length 5 about 4.9 x 4.9 km, 6 about 1.2 x 0.6 km (equator) | Near points can share no prefix; cells narrow poleward |
| S2 | Sphere on cube, 30 levels, Hilbert 64-bit IDs; regions become ranges | Complex library |
| H3 | Hexagons, 16 resolutions, 12 pentagons; zone analytics, dispatch | Parents only approximate children |
| Quadtree | Split crowded cells; in memory | Update churn |
| R-tree | Bounding boxes for polygons (PostGIS) | Overlap degrades search |

Pitfalls: hot downtown cells, wrong resolution, persisting every driver ping.

### Inverted index

Tokenize and stem; map term to sorted postings with frequencies and positions in immutable, merged segments. Cost: indexing lag, merge I/O, reindex on analyzer change.

**BM25:** sum over query terms of `IDF * tf*(k1+1) / (tf + k1*(1-b + b*len/avglen))`; k1 saturates repetition (typically 1.2), b normalizes length (0.75). At average length tf=1 gives 1.0 x IDF, tf=10 about 1.96, never above 2.2. Misses synonyms: add vector search or reranking. Reciprocal rank fusion merges ranked lists without score calibration.

## Scatter-gather and tail latency

A coordinator queries one replica per shard and merges top-k.

- Document partitioning: easy writes, every query hits all shards. Term partitioning: less fan-out, hot posting lists.
- Per-shard IDF skews scores on small or uneven shards; global statistics cost a round trip.
- Offset 10,000, size 10, over 20 shards means 200,200 candidates; use cursors.
- Merged per-shard top-K counts are exact only if each key lives on one shard.

**Fan-out:** P(slow) = 1-(1-p)^n. p=1%, n=100 gives 63%. To stay at 1%, each leaf may be slow 0.01% of the time.

| Technique | How | Cost |
|---|---|---|
| Hedge | Duplicate after p95 delay | About 5% more load; idempotent only; cap it |
| Tied request | Enqueue twice; first to start cancels other | Cancellation plumbing |
| Micro-partitions | Move or replicate hot ones | Coordination |
| Probation | Sideline slow nodes | Less capacity |
| Partial results | Return at deadline | Incompleteness |

**Retries multiply:** 3 attempts at each of 5 layers is 243 bottom calls. Retry in one layer with a budget, backoff and jitter; propagate deadlines.

## Load balancing and rate limiting

- Round robin ignores uneven cost; least-loaded can funnel traffic into a fast-failing node.
- **Two choices:** sample two backends, take the less loaded. Maximum load drops from about ln n/ln ln n to ln ln n/ln 2 plus a constant (simulated, 100,000 balls and bins: 8 vs 4). Tolerates stale data; picking the global minimum herds. Cost: load tracking.
- **Token bucket:** rate r, burst b; at most b + r*t per interval; downstream absorbs bursts.
- **Fixed window** passes 2x at boundaries; **sliding log** is exact but memory-heavy.
- **Sliding counter:** `prev*(window-elapsed)/window + curr`; prev 80, curr 30, 15 s of 60 gives 90. Assumes even spread.
- Central counter: accurate, extra hop. Local quotas: fast, can overshoot.

## Queueing basics

- **Little's law:** L = lambda x W (stable system). 2,000 req/s x 50 ms = 100 in flight.
- **M/M/1:** mean time = 1/(mu - lambda) = service time/(1 - utilization).

| Utilization | 50% | 70% | 80% | 90% | 95% | 99% |
|---|---|---|---|---|---|---|
| Latency multiple | 2x | 3.3x | 5x | 10x | 20x | 100x |

- M/M/1 p99 response is about 4.6x the mean.
- Pooling helps: at 80%, two servers sharing a queue average 2.8x service time versus 5x with separate queues.
- Service-time variance lengthens waits.
- Bound queues and shed early (CoDel or LIFO drops abandoned work); some requests are rejected on purpose.
- Models assume random arrivals; load test.

## Batch and stream computation

**MapReduce:** map, shuffle by key, reduce; runtime re-runs failed tasks. A combiner pre-aggregates (associative, commutative only). Cost: disk, network, latency.

```
map(doc):          for w in doc: emit(w, 1)
reduce(w, counts): emit(w, sum(counts))
```

**Spark:** lazy partitioned transformations; lost partitions recomputed from lineage; shuffles cost most.

**Streaming** (Flink; Dataflow model/Beam): input is never known complete, so trade correctness, latency and cost.
- Window on event time: tumbling, sliding, session.
- **Watermark:** with 10 s allowed disorder, the 12:00-12:01 window fires after an event stamped 12:01:10 or later. Late events are dropped, sidelined or revise results.
- Checkpoints + source replay recover state; end-to-end exactly-once needs transactional or idempotent sinks.
- Costs: large state, checkpoint overhead, upgrades.

**Skew:** salt hot keys, aggregate twice.

**Ad clicks:** log by ad ID; (ad, minute) windows; dedup by click ID; HLL uniques; idempotent upserts; batch recompute for billing. Cost: two paths to reconcile.

## Changed since the 2017 primer

- Consistent hashing, scatter-gather and MapReduce were only listed as under development; fencing, sagas, CRDTs, sketches and tail latency are thin or absent.
- UUIDv7 standardized (May 2024).
- Kafka needs no ZooKeeper from 4.0.
- Cache locks are not a safe correctness default.
- Bounded-error cloud clocks are no longer Google-only.
- Durable-execution engines (e.g. Temporal) commonly orchestrate sagas.
- State the consistency model and latency cost; bare CP/AP labels mislead.

## Interview one-liners

- "Modulo remaps nearly everything; a ring moves about 1/N."
- "A lease can expire while you're paused; storage checks a fencing token."
- "2PC blocks; replicate it, use a saga, or stay on one shard."
- "R+W>N gives overlap, not linearizability."
- "Bloom has no false negatives; Count-Min never undercounts."
- "LSM buys write speed with compaction."
- "At-least-once plus idempotency is effectively once."
- "Concurrency equals throughput times latency."

## Volatile facts (verify before quoting)

| Fact | As of | Source |
|---|---|---|
| Kafka 4.0 removed ZooKeeper | March 2025 | https://kafka.apache.org/blog/2025/03/18/apache-kafka-4.0.0-release-announcement/ |
| Redis added `DELEX` compare-and-delete in 8.4 | December 2026 | https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/ |
| etcd 3.4.3 locks lost about 18% of acked updates in a Jepsen test | version 3.4.3 | https://jepsen.io/analyses/etcd-3.4.3 |
| etcd suits up to several GB | December 2026 | https://etcd.io/docs/latest/learning/why/ |
| Cassandra gossips every second | December 2026 | https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html |
| Cassandra hint window default 3 hours | December 2026 | https://cassandra.apache.org/doc/latest/cassandra/managing/operating/hints.html |
| Cassandra phi threshold default 8 (unverified) | December 2026 | https://docs.datastax.com/en/cassandra-oss/3.0/cassandra/architecture/archDataDistributeFailDetect.html |
| Envoy Maglev table size 65,537 | December 2026 | https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/load_balancers |
| AWS offers microsecond clocks via ClockBound; Aurora DSQL relies on its time service (unverified) | December 2026 | https://github.com/aws/clock-bound |
| Hosted Fauna (Calvin-inspired) ended (unverified) | May 2025 | https://forums.fauna.com/t/fauna-service-is-ending-on-may-30-2025/4164 |

## Sources

- https://arxiv.org/abs/1406.2294
- https://arxiv.org/abs/1608.01350
- https://en.wikipedia.org/wiki/Consistent_hashing
- https://en.wikipedia.org/wiki/Rendezvous_hashing
- https://blog.acolyer.org/2016/03/21/maglev-a-fast-and-reliable-software-network-load-balancer/
- https://en.wikipedia.org/wiki/Raft_(algorithm)
- https://en.wikipedia.org/wiki/Paxos_(computer_science)
- https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html
- http://antirez.com/news/101
- https://builder.aws.com/content/3Ev0vH0hfkcUizISUWYTvHibtcp/leader-election-in-distributed-systems
- https://en.wikipedia.org/wiki/Two-phase_commit_protocol
- https://microservices.io/patterns/data/saga.html
- https://tikv.org/deep-dive/distributed-transaction/percolator/
- https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/
- https://docs.cloud.google.com/spanner/docs/true-time-external-consistency
- https://www.cockroachlabs.com/blog/living-without-atomic-clocks/
- https://www.rfc-editor.org/rfc/rfc9562
- https://github.com/twitter-archive/snowflake/tree/snowflake-2010
- https://instagram-engineering.com/1cf5a71e5a5c
- https://usenix.org/system/files/atc22-elhemali.pdf
- https://en.wikipedia.org/wiki/SWIM_Protocol
- https://crdt.tech/
- https://en.wikipedia.org/wiki/Operational_transformation
- https://www.figma.com/blog/how-figmas-multiplayer-technology-works/
- https://en.wikipedia.org/wiki/Bloom_filter
- https://en.wikipedia.org/wiki/HyperLogLog
- https://en.wikipedia.org/wiki/Count%E2%80%93min_sketch
- https://github.com/facebook/rocksdb/wiki/Leveled-Compaction
- https://en.wikipedia.org/wiki/Geohash
- https://www.elastic.co/blog/practical-bm25-part-2-the-bm25-algorithm-and-its-variables
- https://blog.acolyer.org/2015/01/15/the-tail-at-scale/
- https://sre.google/sre-book/load-balancing-datacenter/
- https://sre.google/sre-book/addressing-cascading-failures/
- https://en.wikipedia.org/wiki/Little%27s_law
- https://en.wikipedia.org/wiki/M/M/1_queue
- https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/time/
