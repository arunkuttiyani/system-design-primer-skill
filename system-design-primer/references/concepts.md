# Core fundamentals

Last reviewed: December 2026.

Open this when you need the basic trade-off behind a concept or component.

Based on the System Design Primer (2017), corrected and extended; do not attribute every point to the primer.

## Decision table

| Need | Default choice | Choose otherwise when |
|---|---|---|
| More web or app capacity | Stateless instances behind a load balancer | One bigger box still meets load and availability targets |
| Static or cacheable content | Pull CDN | Large, known, rarely changing catalogue: push |
| Primary datastore | Relational database | Access pattern, scale or data shape clearly favours another store |
| Read load | Indexes, then cache-aside, then read replicas | Reads must be current: read the primary |
| Write load | Tune and scale the single primary first | Still saturated: split by function, then shard or use distributed SQL |
| Slow or deferrable work | Queue plus idempotent workers | The caller needs the result now |
| Public API | REST over HTTPS | Varied clients: consider GraphQL |
| Internal calls | RPC (for example gRPC) | Consumers react to facts later: events |
| Code structure | Modular monolith | A named reason to split a service |

## Starting point

Learn in this order: vertical vs horizontal scaling, caching, load balancing, replication, partitioning. The primer's introductory readings are old: use them for ideas, not tooling.

- **Vertical scaling:** a bigger machine. Simple and goes a long way. Cost: a hard ceiling, a single point of failure, disruptive resizing.
- **Horizontal scaling:** more machines. Cost: coordination, stateless service design, more connections into databases and caches.

## Performance vs scalability

- **Scalable:** capacity grows roughly in proportion to resources added, in request volume or data size.
- Slow for one user is a performance problem. Fast for one user but slow under load is a scalability problem.
- **Cost:** designing for scale you will not reach adds complexity and often slows the single-user path.
- **Go deeper:** `architecture.md` (staged scaling).

## Latency vs throughput

- **Latency:** time for one operation. **Throughput:** operations per unit time.
- Aim for the highest throughput at acceptable latency, stated as percentiles (p99), not averages.
- **Cost:** batching and deep queues raise throughput and also latency; running near full utilisation makes tail latency climb sharply.
- **Go deeper:** `estimation.md`; `building-blocks.md` (queueing, tail latency).

## Everything is a trade-off

For every component, name its benefit, cost, failure mode and simpler alternative. Add pieces only for a stated requirement or measured bottleneck: benchmark, profile, fix, repeat.

**Cost:** each added component is more to operate, monitor and secure.

## CAP and PACELC

CAP is about behaviour **during a network partition**: a system cannot keep both linearizable consistency (C) and a response from every non-failed node (A). The primer's "pick two of three" framing misleads, because partitions are not optional.

- **CP behaviour:** refuse or time out rather than return stale or conflicting data. Cost: errors during partitions.
- **AP behaviour:** keep answering and reconcile later. Cost: stale reads, conflicting writes.
- **PACELC:** if partitioned, choose availability or consistency; else choose latency or consistency. The "else" branch governs normal operation: synchronous replication costs latency, asynchronous costs staleness.

Many systems fit neither label, and choices differ per operation. Say what users see.

**Go deeper:** `data.md` (CAP and PACELC, consistency models).

## Consistency patterns

| Pattern | Promise | Fits | Disadvantage |
|---|---|---|---|
| Weak | A read may never see a write; best effort | Live voice, video, game state, disposable cache entries | Lost or stale data is normal |
| Eventual | Replicas converge once writes stop; no inherent time bound | DNS, feeds, counters, async replicas | Stale or out-of-order reads |
| Strong (linearizable) | Reads see the latest acknowledged write | Locks, uniqueness, balances | Coordination latency; unavailable to some clients in a partition |

- A relational database is not automatically strong: replicas can lag (even some synchronous setups), and default isolation levels permit anomalies.
- Useful middle ground: **read-your-writes** (users see their own changes) and causal consistency.

**Go deeper:** `data.md` (consistency models and isolation, replica lag).

## Availability patterns

Availability comes from redundancy plus a tested way to switch to it.

| Pattern | How it works | Disadvantage |
|---|---|---|
| Active-passive failover | A standby takes over when health checks or heartbeats fail | Idle capacity; takeover delay; false detection |
| Active-active | All nodes serve; traffic is spread by DNS, anycast or a load balancer | Write conflicts if stateful; survivors need spare capacity |
| Replication | Copies of data on other nodes (see Databases) | Lag, or write latency if synchronous |

Both failover forms need more hardware. Stateful failover can lose recent writes, or produce two primaries (split-brain) unless the old one is fenced.

**Availability math**
- 99.9% allows about 8.8 hours of downtime a year; 99.99% about 52.6 minutes.
- Dependencies in series multiply: two at 99.9% give about 99.8%.
- Redundant copies: `1 - (1 - a)(1 - b)`, so two at 99.9% give 99.9999% **only if failures are independent**. Shared deploys, config and control planes usually break that assumption.

**Go deeper:** `reliability.md` (SLOs, failover, multi-region); `building-blocks.md` (fencing).

## Domain name system (DNS)

Resolves names to addresses through a hierarchy of root, top-level and authoritative servers. Clients ask a recursive resolver (ISP, company or public), and answers are cached for the record's **TTL**.

- Records: **A/AAAA** (IPv4/IPv6 address), **CNAME** (alias; not allowed at a zone apex), **NS** (name servers), **MX** (mail).
- Managed DNS can route by weight, latency, geography or health.

**Disadvantages:** cached answers delay failover; lookups add some latency; resolver-based geo routing is approximate; DNS and the automation editing it are a failure domain and attack target.

**Go deeper:** `networking-caching-apis.md` (DNS, anycast).

## Content delivery network (CDN)

Edge servers that cache and serve content near users, offloading the origin. Modern CDNs also carry dynamic traffic and run edge code, not just static files.

| Type | How | Fits | Disadvantage |
|---|---|---|---|
| Pull | Edge fetches from the origin on a miss | Most web traffic | Slow first request; origin spikes after expiry or purge |
| Push | You upload content ahead of demand | Large, known, rarely changing files | You manage uploads and expiry; storage cost |

**General disadvantages:** usage cost, stale content until TTL or purge, risk of caching private responses under a wrong cache key. Versioned URLs make invalidation easier.

**Go deeper:** `networking-caching-apis.md` (HTTP caching, CDN and edge).

## Load balancer

Spreads traffic over healthy instances; often terminates TLS and offers session affinity. Usually a managed service or software (NGINX, HAProxy, Envoy).

- **Layer 4:** routes connections by address and port. Cheap and fast, blind to request content.
- **Layer 7:** routes by host, path, headers or cookies. More capable, more CPU and latency.
- Algorithms: round robin or weighted, least requests, power of two choices, hash-based affinity.
- Long-lived HTTP/2 and gRPC connections balance poorly behind L4 alone.
- Keep app servers **stateless**: sessions and uploads go to a shared store or object storage.

**Disadvantages:** another hop and component; can be a bottleneck, or a single point of failure unless redundant; affinity unbalances load and loses sessions when an instance dies.

**Go deeper:** `networking-caching-apis.md` (load balancing).

## Reverse proxy

A front door that forwards client requests to internal servers. It hides backends and can handle TLS, compression, caching, static files and connection limits. Useful even with one server; a load balancer matters once there are several. One product often does both jobs. An **API gateway** is a reverse proxy with API concerns such as authentication and rate limiting.

**Disadvantages:** added complexity and a hop; a single instance is a single point of failure; business logic tends to creep into it.

**Go deeper:** `networking-caching-apis.md` (API gateway and service mesh).

## Application layer

Separating the web tier from application services lets each scale and deploy independently; workers handle background jobs.

- **Microservices:** independently deployable services owning their data. The primer favours them readily; the usual default now is a **modular monolith**, splitting only for a named reason (scaling shape, isolation, compliance, team ownership).
- **Service discovery:** finding healthy instances. Platform DNS (for example in Kubernetes) often suffices; otherwise a registry such as Consul, etcd or ZooKeeper.

**Disadvantages:** network latency, partial failure, distributed data, harder debugging, per-service operations. A registry is itself a critical dependency.

**Go deeper:** `architecture.md`; `reliability.md` (timeouts, retries, breakers).

## Databases

### Relational (SQL)

Tables, joins, constraints and **ACID** transactions: atomicity, consistency (declared rules hold), isolation (strength depends on the chosen level), durability.

**Disadvantage:** a single primary limits write capacity, and schema changes on large tables need care.

### Scaling techniques

| Technique | What it does | Main disadvantage |
|---|---|---|
| Primary/replica (single-leader) | Primary takes writes; replicas serve reads | Replica lag; failover can lose acknowledged writes if async |
| Multi-primary (multi-leader) | Several nodes accept writes | Conflicts, or high latency to coordinate |
| Federation (functional split) | Separate database per domain | No joins or transactions across them |
| Sharding | Rows split by a partition key | Hot shards, cross-shard queries, resharding |
| Denormalization | Store redundant copies for cheaper reads | Copies drift; writes cost more |
| SQL tuning | Measure, then fix queries, indexes and schema | Indexes slow writes and take space |

- Order of attack: queries and indexes, connection pooling, cache, replicas, functional split, then sharding.
- **Distributed SQL** (for example Spanner, CockroachDB) shards and replicates for you, at the price of commit latency and compatibility gaps.

**Tuning corrections:** MySQL 8.0 removed the query cache. `CHAR` for speed and `VARCHAR(255)` as a magic size are not general rules. A signed `INT` tops out near 2.1 billion, so use 64-bit IDs for growth.

### NoSQL

| Family | Fits | Main disadvantage |
|---|---|---|
| Key-value (for example DynamoDB, Redis) | Lookups by key | Other access patterns are awkward |
| Document (for example MongoDB) | Nested, aggregate-shaped records | Duplication; cross-document work costs more |
| Wide-column (for example Cassandra, Bigtable) | Huge write volume, queries by partition key and range | Tables designed around queries; weak ad hoc querying |
| Graph (for example Neo4j) | Deep relationship traversal | Harder to partition; smaller ecosystem |

- **BASE** (basically available, soft state, eventual consistency) describes a style, not every NoSQL product. Many now offer transactions or strong reads, with limits.
- Search engines are usually derived indexes, not the source of truth.

**SQL or NoSQL:** start relational for structured data, relationships and transactions. Choose a NoSQL family when access patterns are known and narrow, the data shape fits, or write volume and size exceed what one primary handles well. "Many terabytes" or "flexible schema" alone does not decide it.

**Go deeper:** `data.md` (store choice, replication, sharding, storage engines).

## Caching

Keeps copies of expensive results closer to the reader: browser, CDN, reverse proxy, in-memory store (for example Redis, Valkey, Memcached), database buffers.

- Cache **objects** by stable key where possible. Caching raw query results makes invalidation hard.
- Set TTLs and an eviction policy such as LRU.

| Update strategy | How | Disadvantage |
|---|---|---|
| Cache-aside | App reads cache, on a miss reads the database and fills the cache | Misses cost extra trips; stale values and fill races |
| Write-through | Write goes to cache and database before acknowledging | Slower writes; caches data nobody reads |
| Write-behind | Acknowledge from cache, persist later | Acknowledged writes can be lost |
| Refresh-ahead | Reload hot keys before expiry | Wasted load if prediction is poor |

Default: cache-aside, and delete the key on write.

**Disadvantages:** invalidation and consistency; stampedes when a hot key expires; hot keys; a cold or failed cache can overload the database.

**Go deeper:** `networking-caching-apis.md` (strategies, failure modes, invalidation).

## Asynchronism

Move slow or bursty work out of the request path.

- **Message queue:** producers send, consumers process and acknowledge (for example SQS, RabbitMQ).
- **Partitioned log:** retained, replayable stream with ordering per partition (for example Kafka).
- **Task queue:** job execution with scheduling and retries (for example Celery).
- **Back pressure:** bound queues; reject or shed when full (429 or 503), and have clients retry with exponential backoff, jitter and a retry cap.

Delivery is commonly at-least-once, so make consumers **idempotent**. Redis can serve as a broker, but durability depends on the structure used and persistence settings.

**Disadvantages:** added delay and moving parts, duplicates, reordering, poison messages, backlogs that hide failure. Stay synchronous for cheap work or when the caller needs the answer.

**Go deeper:** `messaging.md` (delivery semantics, outbox, sagas, real-time delivery).

## Communication

### HTTP

Stateless request/response protocol. HTTP/1.1 and HTTP/2 run over TCP; **HTTP/3 runs over QUIC, which uses UDP**. Stateless messages let proxies balance, cache and compress them.

| Method | Use | Safe | Idempotent |
|---|---|---|---|
| GET | Read | Yes | Yes |
| POST | Create or trigger | No | No |
| PUT | Create or replace | No | Yes |
| PATCH | Partial update | No | Not guaranteed |
| DELETE | Remove | No | Yes |

Idempotent means repeating the request has the same intended effect as sending it once. Cache mostly GET. Make retried POSTs safe with an **idempotency key**.

**Disadvantage:** header and request/response overhead; server push needs SSE or WebSocket.

### TCP and UDP

| | TCP | UDP |
|---|---|---|
| Gives | Ordered, reliable byte stream with flow and congestion control | Independent datagrams |
| Use for | Most APIs, databases, mail, file transfer | DNS, real-time media, games, base for QUIC |
| Disadvantage | Handshake cost; head-of-line blocking; connection state | Loss, reordering and congestion are your problem |

Pool connections. Streamed video-on-demand usually travels over HTTP, not raw UDP.

### RPC and REST

| | RPC | REST |
|---|---|---|
| Model | Call a procedure on another service | Act on resources with HTTP methods |
| Fits | Internal calls; gRPC or Thrift with typed schemas | Public APIs; HTTP caching and tooling |
| Disadvantage | Couples caller to service; looks local but fails like a network | Awkward for actions and complex queries; over- or under-fetching, round trips |

Strict REST includes hypermedia links (HATEOAS), which many "REST" APIs omit. Set a timeout or deadline on every remote call.

**Go deeper:** `networking-caching-apis.md` (protocols, API styles, rate limiting).

## Security

Hygiene floor:

| Practice | Disadvantage |
|---|---|
| Encrypt in transit and at rest | Key management and rotation work |
| Parameterized queries (SQL injection); context-aware output encoding (XSS); validate input | Validation or sanitising alone is not enough |
| Authenticate every caller; authorize every object access | Policy complexity, extra checks |
| Least privilege; secrets in a secrets manager | Friction, more setup |
| Expose only the edge; app and data tiers private | More network design; not a substitute for identity |
| Rate limit and log security events | False positives; log cost and sensitive data in logs |

The primer's AWS example opens SSH to listed IPs; prefer audited, identity-based access with no open admin port.

**Go deeper:** `security.md` (threat models, identity, tenancy, privacy, supply chain).

## Beyond the primer

| Topic | Cost to name | File |
|---|---|---|
| Consistent hashing, scatter-gather, MapReduce | Uneven load; tail latency; batch delay | `building-blocks.md` |
| SLOs, observability, safe deploys | Instrumentation and process effort | `reliability.md` |
| LLM and agent systems | Cost, latency, non-determinism | `ai-systems.md` |

Worked designs: `case-studies.md`, `real-world.md`.

## Changed since the 2017 primer

- Master/slave is now primary/replica or leader/follower.
- CAP "pick two" gives way to PACELC and named consistency models.
- HTTP/3 runs over QUIC, not TCP.
- Modular monolith first; microservices are not the assumed destination.
- Replayable logs and idempotency are basic vocabulary.
- Distributed SQL widens the SQL vs NoSQL choice.
- Security now centres on identity, authorization and threat models.

## Interview one-liners

- "Partitions are not optional; the question is what we give up when one happens, and what latency we pay otherwise."
- "Redundancy only multiplies nines if failures are independent."
- "A cache is a second copy, so tell me how it goes stale."
- "A queue buys time, not capacity: consumers must still keep up on average."
- "I'd start with one relational database and name the signal that would make me change."

## Volatile facts (verify before quoting)

See `freshness.md` for how to verify.

| Fact | As of | Source URL |
|---|---|---|
| MySQL 8.4 removed the old master/slave replication statements | 2024 | https://docs.oracle.com/cd/E17952_01/mysql-8.4-relnotes-en/news-8-4-0.html |
| Kafka 4.0 removed ZooKeeper (KRaft only) | March 2025 | https://kafka.apache.org/blog/2025/03/18/apache-kafka-4.0.0-release-announcement/ |
| Redis 8 added an AGPLv3 licence option | May 2025 | https://redis.io/blog/agplv3/ |
| Valkey is a BSD-3 fork of Redis 7.2.4 | December 2026 | https://valkey.io/blog/ |

## Sources

- https://www.cs.umd.edu/~abadi/papers/abadi-pacelc.pdf
- https://www.postgresql.org/docs/current/transaction-iso.html
- https://www.rfc-editor.org/rfc/rfc9114.html
- https://docs.oracle.com/cd/E17952_01/mysql-8.4-relnotes-en/news-8-4-0.html
- https://kafka.apache.org/blog/2025/03/18/apache-kafka-4.0.0-release-announcement/
- https://redis.io/blog/agplv3/
- https://valkey.io/blog/
- System Design Primer (CC BY 4.0): https://github.com/donnemartin/system-design-primer
