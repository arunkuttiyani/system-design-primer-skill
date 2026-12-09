# System design concepts

Condensed from the System Design Primer's "Index of system design topics". Each
topic gives what it is, when it helps, and its disadvantages. Everything is a
trade-off.

Contents: [Starting point](#starting-point) · [Performance vs scalability](#performance-vs-scalability) · [Latency vs throughput](#latency-vs-throughput) · [CAP](#availability-vs-consistency-cap) · [Consistency patterns](#consistency-patterns) · [Availability patterns](#availability-patterns) · [DNS](#domain-name-system-dns) · [CDN](#content-delivery-network-cdn) · [Load balancer](#load-balancer) · [Reverse proxy](#reverse-proxy-web-server) · [Application layer](#application-layer) · [Database](#database) · [Cache](#cache) · [Asynchronism](#asynchronism) · [Communication](#communication) · [Security](#security)

---

## Starting point

Learn the basics in this order: vertical vs horizontal scaling, caching, load balancing, database replication, database partitioning. The primer's recommended starting material: the Harvard scalability lecture (video) and the "Scalability for Dummies" series (clones, databases, caches, asynchronism). Then study the three high-level trade-offs below.

## Performance vs scalability

- A service is **scalable** if performance increases in proportion to resources added. Usually that means serving more units of work, but it can mean handling larger units (growing datasets).
- Performance problem: slow for a single user. Scalability problem: fast for one user, slow under heavy load.

## Latency vs throughput

- **Latency**: time to perform an action or produce a result. **Throughput**: number of actions or results per unit time.
- Aim for **maximal throughput with acceptable latency**.

## Availability vs consistency (CAP)

In a distributed system you can have only two of three guarantees:
- **Consistency**: every read gets the most recent write, or an error.
- **Availability**: every request gets a response, with no guarantee it is the latest data.
- **Partition tolerance**: the system keeps operating despite network partitions.

Networks are unreliable, so you must support partition tolerance. The real software trade-off is consistency vs availability.

- **CP** (consistency + partition tolerance): waiting for a partitioned node can time out. Choose when the business needs atomic reads and writes.
- **AP** (availability + partition tolerance): returns the most readily available version, possibly stale; writes propagate after the partition heals. Choose when eventual consistency is acceptable or the system must keep working despite external errors.

## Consistency patterns

With multiple copies of data you must decide how to synchronize them.
- **Weak**: after a write, reads may or may not see it (best effort). Seen in memcached. Fits realtime use: VoIP, video chat, multiplayer games (you do not hear what was said while you lost signal).
- **Eventual**: reads will eventually see the write, typically within milliseconds; replication is asynchronous. Seen in DNS and email. Fits highly available systems.
- **Strong**: reads see the write; replication is synchronous. Seen in file systems and RDBMSes. Fits systems that need transactions.

## Availability patterns

Two complementary patterns: **fail-over** and **replication**.

**Fail-over**
- **Active-passive** (master-slave failover): heartbeats between active and standby. If the heartbeat stops, the passive takes over the active's IP and resumes service. Downtime depends on hot vs cold standby. Only the active serves traffic.
- **Active-active** (master-master failover): both serve traffic and share load. Public-facing: DNS must know both public IPs. Internal: application logic must know both servers.
- Disadvantages: more hardware and complexity; possible data loss if the active fails before new writes replicate to the passive.

**Replication**: see master-slave and master-master under Database.

**Availability in numbers** (uptime as a percentage, counted in "nines")
- 99.9% (three 9s): 8h 45m 57s/year, 43m 49.7s/month, 10m 4.8s/week, 1m 26.4s/day.
- 99.99% (four 9s): 52m 35.7s/year, 4m 23s/month, 1m 5s/week, 8.6s/day.
- **In sequence**: `A_total = A_foo * A_bar`. Two 99.9% components give about 99.8%.
- **In parallel**: `A_total = 1 - (1 - A_foo)(1 - A_bar)`. Two 99.9% components give 99.9999%.

## Domain name system (DNS)

Translates a domain name to an IP address. Hierarchical, with a few authoritative servers at the top. Your router or ISP says which DNS servers to query. Lower-level servers cache mappings, which can go stale due to propagation delay; browsers and OSes cache for a time set by the **TTL**.

Record types: **NS** (name servers for the domain), **MX** (mail servers), **A** (name to IP), **CNAME** (name to another name or to an A record).

Managed DNS (CloudFlare, Route 53) can route by: weighted round robin (keep traffic off servers under maintenance, balance varying cluster sizes, A/B testing), latency-based, geolocation-based.

Disadvantages: a slight lookup delay (mitigated by caching); management is complex and generally in the hands of governments, ISPs and large companies; DNS providers have been DDoS targets.

## Content delivery network (CDN)

A globally distributed network of proxy servers serving content from locations near the user. Typically static files (HTML/CSS/JS, photos, video); some CDNs such as CloudFront also support dynamic content. Improves performance by serving from nearby data centers and by offloading your servers.

- **Push CDN**: you upload content when it changes and rewrite URLs to the CDN; you control expiry and updates. Minimizes traffic but maximizes storage. Good for low-traffic sites or content that rarely changes.
- **Pull CDN**: the CDN fetches from your server on the first request, then caches for a TTL. The first request is slower. Minimizes CDN storage but can create redundant traffic if files expire before they change. Good for heavy-traffic sites; only recently requested content stays on the CDN.

Disadvantages: cost can be significant (weigh against costs without a CDN); content may be stale until TTL expiry; static URLs must change to point at the CDN.

## Load balancer

Distributes incoming requests across computing resources (app servers, databases) and returns the response to the right client. Benefits: avoids unhealthy servers, avoids overload, helps eliminate a single point of failure. Hardware (expensive) or software (HAProxy, NGINX). Also provides **SSL termination** (decrypt incoming and encrypt outgoing so backends skip the cost and you avoid installing certs everywhere) and **session persistence** (cookies route a client to the same instance when apps do not track sessions).

Run several in active-passive or active-active to avoid a single point of failure. Routing metrics: random, least loaded, session/cookies, round robin or weighted round robin, layer 4, layer 7.

- **Layer 4**: looks at transport-layer info (source and destination IP and ports), not packet contents; forwards packets and does NAT. Less time and compute than L7 at the cost of flexibility, though the gap is small on modern hardware.
- **Layer 7**: looks at the application layer (headers, message, cookies). Terminates the connection, reads the message, picks a server, opens a new connection. Example: route video traffic to video servers and billing traffic to security-hardened servers.

**Horizontal scaling**: scale out on commodity machines (cheaper, higher availability, easier hiring) rather than **vertical scaling** (a bigger, more expensive box). Disadvantages: more complexity and cloning; servers must be **stateless** (no sessions or profile pictures stored locally; keep sessions in a database or a persistent cache such as Redis or Memcached); downstream caches and databases must handle more simultaneous connections.

Load balancer disadvantages: can become a bottleneck if under-resourced or misconfigured; adds complexity; a single LB is itself a single point of failure, and adding more adds more complexity.

## Reverse proxy (web server)

Centralizes internal services behind a unified public interface; forwards requests to a server that can fulfil them. Benefits: security (hide backend info, blacklist IPs, limit connections per client), scalability and flexibility (clients see only the proxy's IP), SSL termination, compression, caching, serving static content directly.

**Load balancer vs reverse proxy**: an LB is useful with multiple servers, often routing to a set serving the same function. A reverse proxy is useful even with one server. NGINX and HAProxy do both at layer 7.

Disadvantages: more complexity; a single reverse proxy is a single point of failure, and multiple (failover) adds more complexity.

## Application layer

Separating the web layer from the application (platform) layer lets you scale and configure each independently; adding an API means adding app servers, not necessarily web servers. The **single responsibility principle** favors small, autonomous services working together; small teams with small services can plan more aggressively for growth. Workers in this layer enable asynchronism.

- **Microservices**: independently deployable, small, modular services; each runs its own process and communicates through a lightweight, well-defined mechanism. For a Pinterest-like product: user profile, follower, feed, search, photo upload.
- **Service discovery**: Consul, Etcd, ZooKeeper track registered names, addresses and ports; health checks (often an HTTP endpoint) verify integrity. Consul and Etcd include a built-in key-value store for config and shared data.

Disadvantages: loosely coupled services need a different approach to architecture, operations and process than a monolith; microservices add deployment and operational complexity.

## Database

### Relational database (RDBMS)
Data organized in tables. **ACID** transaction properties: **Atomicity** (all or nothing), **Consistency** (valid state to valid state), **Isolation** (concurrent execution equals serial execution), **Durability** (committed stays committed).

Scaling techniques: master-slave replication, master-master replication, federation, sharding, denormalization, SQL tuning.

**Master-slave replication**: master serves reads and writes and replicates to slaves that serve only reads (slaves can replicate to further slaves). If the master goes down, the system runs read-only until a slave is promoted or a new master is provisioned. Disadvantage: promotion logic is needed.

**Master-master replication**: both masters serve reads and writes and coordinate on writes; if one fails the system continues with both. Disadvantages: needs a load balancer or application logic to choose where to write; most are loosely consistent (violating ACID) or have higher write latency from synchronization; conflict resolution gets harder with more write nodes and higher latency.

**Replication disadvantages (both)**: data loss if the master fails before new writes replicate; reads can be bogged down replaying writes; more read slaves means more replication lag; a master may write with multiple threads while replicas replay on a single thread; more hardware and complexity.

**Federation (functional partitioning)**: split databases by function (for example forums, users, products). Less read/write traffic per database, so less replication lag; smaller databases fit in memory so cache hits improve; no single master serializing writes, so writes run in parallel. Disadvantages: not effective if the schema has huge functions or tables; app logic must pick the database; joins across databases are harder (server link); more hardware and complexity.

**Sharding**: distribute data across databases so each manages a subset (for example users by last-name initial or geography). Same benefits as federation, plus smaller indexes and faster queries; if one shard is down the others still work (add replication to avoid data loss). Disadvantages: app logic must understand shards (complex SQL); lopsided distribution (power users overload a shard); rebalancing is complex, and **consistent hashing** reduces data transfer; cross-shard joins are harder; more hardware and complexity.

**Denormalization**: improve read performance at the cost of some write performance by writing redundant copies to avoid expensive joins. Some RDBMS (PostgreSQL, Oracle) have materialized views to maintain copies. Helps once data is federated/sharded and cross-datacenter joins become costly. Reads can outnumber writes 100:1 or 1000:1. Disadvantages: duplicated data; constraints to keep copies in sync add design complexity; under heavy write load it can perform worse than the normalized version.

**SQL tuning**: benchmark (simulate load, e.g. `ab`) and profile (e.g. slow query log) first. Then:
- *Tighten the schema*: `CHAR` instead of `VARCHAR` for fixed length (fast random access); `TEXT` for large text; `INT` for numbers up to 2^32 (about 4 billion); `DECIMAL` for currency (avoids floating-point error); avoid large `BLOB`s, store a location instead; `VARCHAR(255)` is the largest count that fits in an 8-bit number; set `NOT NULL` where applicable to help search performance.
- *Use good indices*: on columns used in `SELECT`, `GROUP BY`, `ORDER BY`, `JOIN`. Usually self-balancing B-trees, with logarithmic search/insert/delete. Costs: memory and slower writes. For bulk loads it can be faster to drop indices, load, then rebuild.
- *Avoid expensive joins*: denormalize where performance demands.
- *Partition tables*: move hot spots to a separate table to keep them in memory.
- *Tune the query cache*: in some cases it causes performance problems.

### NoSQL
Data in a key-value store, document store, wide column store, or graph database. Data is denormalized; joins are usually done in application code. Most lack true ACID and favor eventual consistency. **BASE** describes them: **B**asically available, **S**oft state (state may change without input), **E**ventual consistency. BASE chooses availability over consistency.

- **Key-value store** (abstraction: hash table): O(1) reads/writes, often memory or SSD backed; can keep keys in lexicographic order for range scans; can store metadata with values. High performance for simple or rapidly changing data (in-memory cache layer). Limited operations push complexity to the app. Basis for document stores and sometimes graph databases. Examples: Redis, Memcached.
- **Document store** (key-value with documents as values): documents (JSON, XML, binary) hold everything about an object; query by internal structure; organized by collections, tags, metadata or directories. Very flexible; good for occasionally changing data. Examples: MongoDB, CouchDB (SQL-like query languages), DynamoDB (key-value and documents), Elasticsearch.
- **Wide column store** (abstraction: nested map `ColumnFamily<RowKey, Columns<ColKey, Value, Timestamp>>`): the basic unit is a column; columns group into column families (like a SQL table); access by row key; each value has a timestamp for versioning and conflict resolution. Bigtable (first), HBase (open-source, Hadoop ecosystem), Cassandra (Facebook); keys kept in lexicographic order for range scans. High availability and scalability; very large datasets.
- **Graph database** (abstraction: graph): nodes are records, arcs are relationships. Optimized for complex relationships (many-to-many, many foreign keys), such as social networks. Relatively new; fewer tools and resources; many are only reachable via REST APIs. Examples: Neo4j, FlockDB.

### SQL or NoSQL
- **Choose SQL for**: structured data, strict schema, relational data, complex joins, transactions, clear scaling patterns, established ecosystem, fast index lookups.
- **Choose NoSQL for**: semi-structured data, dynamic or flexible schema, non-relational data, no need for complex joins, many TB (or PB), very data-intensive workloads, very high IOPS throughput.
- **Data well suited to NoSQL**: rapid ingest of clickstream and log data, leaderboard or scoring data, temporary data like a shopping cart, frequently accessed ("hot") tables, metadata/lookup tables.

## Cache

Caching improves page load times and reduces load on servers and databases. A dispatcher checks whether a request was made before and returns the stored result. Because popular items skew load, a cache in front of a database absorbs uneven loads and spikes.

**Where to cache**: client (OS or browser), CDN, web server (reverse proxy; Varnish serves static and dynamic content), database (tune default cache config to your usage), application (in-memory Memcached or Redis between app and storage; RAM is limited so use eviction such as LRU). Redis adds persistence and built-in data structures like sorted sets and lists. Generally avoid file-based caching because it makes cloning and autoscaling harder.

**What to cache**: two broad categories: database queries and objects. Levels: row, query, fully formed serializable objects, fully rendered HTML.
- *Query-level caching*: hash the query as the key, store the result. Problems: hard to delete cached results of complex queries; when one cell changes you must delete every cached query that might include it.
- *Object-level caching*: assemble data into a class instance or data structure; remove the object when its underlying data changes; lets workers assemble objects from the latest cached object. Good candidates: user sessions, fully rendered pages, activity streams, user graph data.

**When to update the cache**
- **Cache-aside** (lazy loading): the app reads and writes storage; the cache does not talk to storage. Flow: look up in cache (miss), load from DB, add to cache, return. Memcached is typically used this way. Only requested data is cached. Disadvantages: a miss costs three trips; stale data until TTL or write-through; a failed node is replaced by an empty one, raising latency.
  ```python
  def get_user(self, user_id):
      user = cache.get("user.{0}", user_id)
      if user is None:
          user = db.query("SELECT * FROM users WHERE user_id = {0}", user_id)
          if user is not None:
              key = "user.{0}".format(user_id)
              cache.set(key, json.dumps(user))
      return user
  ```
- **Write-through**: the app uses the cache as the main store; the cache synchronously writes to the database. Slow writes but fast reads of just-written data; users tolerate update latency more than read latency; no stale data. Disadvantages: a new node does not cache entries until they are updated (pair with cache-aside); most written data may never be read (use a TTL).
- **Write-behind (write-back)**: add/update in cache, asynchronously write to the store. Faster writes. Disadvantages: data loss if the cache dies before flushing; more complex to implement.
- **Refresh-ahead**: auto-refresh recently accessed entries before they expire. Lower latency than read-through if the cache predicts access well; worse performance if it predicts badly.

Cache disadvantages: keeping it consistent with the source of truth (invalidation is a hard problem); extra application changes (adding Redis/Memcached).

## Asynchronism

Asynchronous workflows cut request time for expensive operations that would otherwise run inline, and let you do time-consuming work in advance (for example periodic aggregation).

- **Message queues** receive, hold and deliver messages. The app publishes a job and tells the user its status; a worker picks it up, processes it, and signals completion. The user is not blocked. Example: posting a tweet appears instantly on your timeline while delivery to all followers takes time. Redis is a simple broker but messages can be lost; RabbitMQ is popular but needs AMQP adaptation and node management; Amazon SQS is hosted but can have high latency and may deliver a message twice.
- **Task queues** receive tasks and data, run them, and deliver results; support scheduling and heavy background computation. Celery (mostly Python).
- **Back pressure**: if queues grow beyond memory you get cache misses, disk reads and slowdown. Limit queue size to keep throughput high and response times good for queued jobs. When full, clients get "server busy" or HTTP 503 and should retry later, ideally with **exponential backoff**.
- Disadvantage: for inexpensive calculations and realtime workflows, synchronous processing may be better; queues add delay and complexity.

## Communication

**HTTP**: request/response protocol for encoding and transporting data between client and server; self-contained, so requests can pass through routers and servers that balance load, cache, encrypt and compress. Application-layer protocol that relies on TCP (or UDP).

| Verb | Description | Idempotent | Safe | Cacheable |
|---|---|---|---|---|
| GET | Reads a resource | Yes | Yes | Yes |
| POST | Creates a resource or triggers processing | No | No | Yes, if the response has freshness info |
| PUT | Creates or replaces a resource | Yes | No | No |
| PATCH | Partially updates a resource | No | No | Yes, if the response has freshness info |
| DELETE | Deletes a resource | Yes | No | No |

(Idempotent means it can be called many times without different outcomes.)

**TCP**: connection-oriented, handshake to open and close. Guarantees delivery, order and integrity via sequence numbers, checksums, acknowledgements and retransmission; also flow control and congestion control. Those guarantees add delay and make it less efficient than UDP. Web servers keep many connections open for throughput, using lots of memory; use **connection pooling** (and UDP where applicable). Use for web servers, database info, SMTP, FTP, SSH. Choose TCP when you need all data intact and want automatic best-estimate use of throughput.

**UDP**: connectionless; guarantees only at the datagram level; datagrams may be out of order or lost; no congestion control; more efficient. Can broadcast to a subnet (useful for DHCP because the client has no IP yet). Use for VoIP, video chat, streaming, realtime multiplayer games. Choose UDP when you need the lowest latency, late data is worse than lost data, or you want your own error correction.

**RPC**: a client runs a procedure in another address space (usually a remote server), coded like a local call. Frameworks: Protobuf, Thrift, Avro. Steps: client program calls the client stub, which marshals the procedure id and arguments; the client communication module sends it; the server communication module hands packets to the server stub, which unmarshals and calls the server procedure; the response reverses the path. RPC is about **exposing behaviors**, often for internal communication where you can hand-craft calls for performance. Disadvantages: tight coupling of client to service implementation; a new API for every operation or use case; hard to debug; may not leverage existing tooling (for example caching RPC calls in Squid takes extra effort).

**REST**: client/server architecture where the client acts on resources managed by the server; communication must be stateless and cacheable. Four qualities: identify resources (same URI regardless of operation), change with representations (verbs, headers, body), self-descriptive errors (use status codes), **HATEOAS** (the response carries the links to valid next actions, so available actions change with resource state). REST is about **exposing data**, minimizes client/server coupling, is common for public HTTP APIs, and being stateless suits horizontal scaling and partitioning. Disadvantages: poor fit when resources are not naturally hierarchical (e.g. "all records updated in the last hour matching these events" needs path + query + body); only a few verbs (moving expired documents to an archive folder does not map cleanly); nested resources need multiple round trips (bad on mobile); responses bloat over time as fields are added for all clients.

| Operation | RPC | REST |
|---|---|---|
| Signup | POST /signup | POST /persons |
| Resign | POST /resign {"personid": "1234"} | DELETE /persons/1234 |
| Read a person | GET /readPerson?personid=1234 | GET /persons/1234 |
| Read a person's items | GET /readUsersItemsList?personid=1234 | GET /persons/1234/items |
| Add an item | POST /addItemToUsersItemsList {"personid","itemid"} | POST /persons/1234/items {"itemid": "456"} |
| Update an item | POST /modifyItem {"itemid","key":"value"} | PUT /items/456 {"key":"value"} |
| Delete an item | POST /removeItem {"itemid": "456"} | DELETE /items/456 |

Rule of thumb from the primer: REST for external, public APIs; RPC for internal service-to-service calls. Choose a native SDK when you know the target platform, want to control how logic is accessed and how errors are handled, and performance and end-user experience are the priority.

## Security

The primer's section is brief. Baseline unless the role demands more:
- Encrypt in transit and at rest.
- Sanitize all user input, or any input parameter exposed to users, to prevent XSS and SQL injection.
- Use parameterized queries to prevent SQL injection.
- Use the principle of least privilege.

The AWS walkthrough adds: open only necessary ports (80, 443, and 22 only for whitelisted IPs), block outbound connections from the web server where possible, put the web server in a public subnet and everything else in a private subnet of a VPC, and whitelist IPs per component. Further reading it lists: API security checklist, security guide for developers, OWASP top ten.

## Gaps in the primer (general knowledge, not from the repo)

These come up in real designs. When you use them, say they go beyond the primer.
- **Consistent hashing** for sharded caches and databases (the primer names it and lists it as under development).
- **Scatter-gather** for distributed search (the primer's Twitter solution mentions it).
- **Rate limiting** and **idempotency keys** for APIs and retries.
- **Log-based message brokers** (Kafka) when ordered, replayable streams matter. The primer lists Kafka among its real-world architecture references.
- **Observability**: metrics, logs, traces, alerting. The AWS solution lists monitoring tools but gives little detail.
