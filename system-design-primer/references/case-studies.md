# System design case studies

The eight worked solutions in the primer, condensed. Each follows the 4-step
framework. Use the closest one as a template, then adapt to the user's problem.
Pair every scaling section with `concepts.md` for trade-offs.

Contents: [Pastebin / Bit.ly](#1-design-pastebincom-or-bitly) · [Twitter](#2-design-the-twitter-timeline-and-search-or-facebook-feed-and-search) · [Web crawler](#3-design-a-web-crawler) · [Mint](#4-design-mintcom) · [Social graph](#5-design-the-data-structures-for-a-social-network) · [Query cache](#6-design-a-key-value-cache-for-search-queries) · [Sales rank](#7-design-amazons-sales-rank-by-category) · [Scaling on AWS](#8-design-a-system-that-scales-to-millions-of-users-on-aws) · [Cross-cutting patterns](#cross-cutting-patterns)

---

## 1. Design Pastebin.com (or Bit.ly)

Bit.ly is the same problem except it stores the original URL instead of the paste contents.

**Scope**: user submits text and gets a random link (default no expiry, optional timed expiry); user opens a link and views contents; anonymous users; monthly visit analytics (not realtime); service deletes expired pastes; high availability. *Out of scope*: accounts, email verification, editing, visibility, custom short links.

**Assumptions**: uneven traffic; short links must be fast; text only; 10 M users; 10 M writes/month; 100 M reads/month; 10:1 read:write. About 4 writes/s and 40 reads/s average, 12.7 GB new content/month.

**Design**: Client, Web Server (reverse proxy), Write API and Read API, SQL database for metadata, Object Store (S3) for paste bodies, Analytics DB.

**Table** `pastes`: `shortlink char(7)` PK, `expiration_length_in_minutes int`, `created_at datetime`, `paste_path varchar(255)`. PK index enforces uniqueness; add an index on `created_at`.

**Create flow**: Client to Web Server to Write API. Write API generates a unique URL, checks the DB for a duplicate (regenerate if taken), saves the row, saves the content to the Object Store, returns the URL.

**URL generation**: MD5 of (user IP + timestamp), or of random data (MD5 is 128-bit and uniformly distributed). Base62-encode it (`[a-zA-Z0-9]`; deterministic; Base64 adds `+` and `/`, which are awkward in URLs). Take the first 7 characters: 62^7 values covers 360 M links.
```python
url = base_encode(md5(ip_address + timestamp))[:URL_LENGTH]
```

**API**: `POST /api/v1/paste` with `{expiration_length_in_minutes, paste_contents}` returns `{shortlink}`; `GET /api/v1/paste?shortlink=...` returns contents, `created_at`, expiry. Use RPC internally.

**Read flow**: Read API looks up the shortlink in SQL; if present, fetch contents from the Object Store; else return an error.

**Analytics**: MapReduce over web server logs. Mapper emits `((year-month, url), 1)`; reducer sums.

**Expiry**: scan the SQL DB for rows whose expiration is past and delete or mark them.

**Scale**: add DNS, CDN, load balancer with multiple web servers, cache (memory cache handles hot pastes and spikes), SQL write master-slave plus read replicas, Analytics DB (Redshift/BigQuery), Object Store. 40 reads/s average is handled by cache + replicas; 4 writes/s is fine for one write master; beyond that use federation, sharding, denormalization, SQL tuning, or move some data to NoSQL.

---

## 2. Design the Twitter timeline and search (or Facebook feed and search)

**Scope**: post a tweet (fan out to followers, with push notifications and emails); view user timeline; view home timeline; search keywords; high availability. *Out of scope*: Firehose, visibility settings (hide @replies, hide retweets), analytics.

**Assumptions**: posting and timeline reads must be fast; read-heavy overall, but ingestion is write-heavy; 100 M active users; 500 M tweets/day; fan-out of 10 deliveries/tweet; 250 B reads/month; 10 B searches/month. About 6,000 tweets/s, **60,000 fan-out writes/s**, 100,000 read requests/s, 4,000 searches/s, 150 TB new content/month.

**Design components**: Web Server (reverse proxy), Write API, Read API, Search API, **Fan Out Service**, User Graph Service, Timeline Service, Tweet Info Service, User Info Service, Search Index Service/Search Cluster (Lucene), Notification Service with a queue, SQL DB (user's own tweets), Memory Cache (home timelines), Object Store (media).

**Post flow**: Write API stores the tweet in the user's timeline in SQL, then calls Fan Out Service, which: asks the User Graph Service for followers (in memory cache), inserts the tweet into each follower's home timeline in the Memory Cache (O(n): 1,000 followers = 1,000 inserts), indexes it in the Search Index Service, stores media in the Object Store, and queues notifications.

**Home timeline cache layout** (Redis list): each entry is `tweet_id (8 B) | user_id (8 B) | meta (1 B)`.

**Home timeline read**: Timeline Service reads ids from the Memory Cache (O(1)), then multigets tweet info (O(n)) and user info (O(n)).

**User timeline read**: straight from the SQL DB.

**Search**: Search Service parses and tokenizes the query (remove markup, split into terms, fix typos, normalize capitalization, convert to boolean operations), then scatter-gathers across the search cluster, and merges, ranks and sorts results.

**API**: `POST /api/v1/tweet`, `GET /api/v1/home_timeline?user_id=`, `GET /api/v1/search?query=`.

**Scale**: the fan-out service is the bottleneck. Users with millions of followers can take minutes to fan out, which causes ordering races with @replies; fix by reordering at serve time. **Do not fan out for highly followed users**: instead query their tweets at read time, merge with the cached timeline, and reorder (hybrid push/pull). Other optimizations: keep only a few hundred tweets per cached home timeline; keep only active users' timelines in cache and rebuild from SQL for users inactive 30+ days (via the user graph); keep a month of tweets in the Tweet Info Service; keep only active users in the User Info Service; keep the search cluster in memory. SQL needs more than read replicas: federation, sharding, denormalization, tuning, and NoSQL for some data.

---

## 3. Design a web crawler

**Scope**: crawl a list of URLs, building a reverse index (word to pages) and static titles and snippets; user searches a term and sees pages with titles and snippets (sketch only); high availability. *Out of scope*: search analytics, personalization, page rank.

**Assumptions**: uneven traffic (some queries very popular); anonymous users; fast results; **must not loop forever on cycles**; 1 B links; refresh about weekly (4 B crawls/month), more often for popular sites; 500 KB/page; 100 B searches/month. About 1,600 writes/s, 40,000 searches/s, 2 PB/month stored. Build with traditional components, not Solr or Nutch.

**Data**: `links_to_crawl` (ranked, e.g. Redis sorted set) and `crawled_links` (url + page signature), in a key-value NoSQL store. Seed the crawl from popular sites that link out.

**Crawl loop** (Crawler Service): take the top-ranked link; if `crawled_similar(signature)` exists, reduce that link's priority (this breaks cycles) and continue; otherwise crawl it: enqueue jobs to the Reverse Index Service and Document Service, create the page signature, remove the link from `links_to_crawl`, insert into `crawled_links`.

Classes sketched: `PagesDataStore` (add/remove/reduce-priority/extract-max-priority/insert-crawled/crawled_similar), `Page` (url, contents, child_urls, signature), `Crawler` (`crawl_page`, `crawl`).

**Duplicates**: URLs: `sort | unique` for small lists; MapReduce emitting only keys with count 1 for 1 B links. Content: generate a signature and compare for similarity (Jaccard index, cosine similarity).

**Freshness**: store a crawl `timestamp`; refresh after a default period (about a week); popular or frequently updated sites more often; mine the mean time between page updates to set the interval; honor `robots.txt`.

**Search flow**: Query API parses the query (same steps as Twitter search), uses the Reverse Index Service to find and rank documents, and uses the Document Service for titles and snippets. API: `GET /api/v1/search?query=` returns title, snippet, link.

**Scale**: Memory Cache for popular queries and spikes; shard and federate the Reverse Index and Document services; crawler keeps its own periodically refreshed DNS cache (DNS lookup can bottleneck); connection pooling (UDP could help); crawling is bandwidth-intensive, so provision bandwidth.

---

## 4. Design Mint.com

**Scope**: user links a financial account; service extracts transactions daily, categorizes them (user can override, no automatic re-categorization), and analyzes monthly spending by category; recommends a budget (user can set their own) and notifies when approaching or exceeding it; high availability. *Out of scope*: extra logging and analytics.

**Assumptions**: uneven traffic; daily auto-update only for users active in the last 30 days; adding or removing accounts is rare; budget notifications need not be instant; 10 M users (10 categories each = 100 M budget items); 50,000 sellers; 30 M accounts; 5 B transactions/month; 500 M reads/month; write-heavy. About 2,000 transactions/s and 200 reads/s; 250 GB new data/month.

**Tables**: `accounts` (id, created_at, last_update, account_url, account_login, account_password_hash, user_id), `transactions` (id, created_at, seller, amount, user_id), `monthly_spending` (id, month_year, category, amount, user_id). Indexes on `id`, `user_id`, `created_at`.

**Connect account**: Client, Web Server, Accounts API, update SQL `accounts`. API: `POST /api/v1/account`.

**Extract transactions** (on link, manual refresh, daily for active users): Accounts API enqueues a job (SQS or RabbitMQ; asynchronous because extraction is slow). The Transaction Extraction Service pulls jobs, extracts from the institution into raw log files in the Object Store, categorizes each transaction via the Category Service, calls the Budget Service to compute monthly spending (which calls the Notification Service when near/over budget), updates `transactions` and `monthly_spending`, and notifies the user.

**Category Service**: seed a seller-to-category dictionary (50,000 sellers x under 255 B is about 12 MB, memory-resident); for unseeded sellers, crowdsource from users' manual overrides, using a heap to find the top override per seller in O(1).

**Budget**: store a generic template by income tier (e.g. housing 40%, food 20%, gas 10%, shopping 20%) and persist only the user's overrides (`budget_overrides`), avoiding 100 M stored rows. Compute monthly spending via SQL on `transactions` or, to cut DB load, a **MapReduce** over the raw log files: log lines `user_id \t timestamp \t seller \t amount`; mapper categorizes and emits `((user_id, year-month, category), amount)` for the current month; reducer sums and triggers budget notifications. Re-run the analysis when a user changes a category.

**Scale**: add a Read API with a Memory Cache (sessions, aggregates, recent transactions) using cache-aside; static content from an Object Store behind a CDN; an Analytics DB (Redshift/BigQuery) instead of the `monthly_spending` SQL table; keep only about a month of `transactions` in the DB and move the rest to a warehouse or Object Store. 200 reads/s is easy with cache + replicas; 2,000 writes/s needs federation, sharding, denormalization, SQL tuning, or NoSQL.

---

## 5. Design the data structures for a social network

**Scope**: user searches for someone and sees the shortest path (chain of friends) to them; high availability.

**Assumptions**: uneven traffic; graph does not fit on one machine; unweighted edges; 100 M users; 50 friends avg (5 B edges); 1 B searches/month (400 searches/s). Use traditional systems, not a graph database or GraphQL.

**Single-machine baseline**: BFS with a queue and a `prev_node_keys` map; reconstruct the path by walking back from the destination.

**Distributed design**: shard users across **Person Servers**; a **Lookup Service** maps `person_id` to Person Server; a **User Graph Service** runs BFS, asking the Lookup Service which Person Server holds each person, then fetching `friend_ids`. `Person` holds `id`, `name`, `friend_ids`. Flow: Client, Web Server, Search API, User Graph Service. API: `GET /api/v1/friend_search?person_id=` returns the path as people with id, name and link.

**Scale / optimizations**: Memory Cache for person data (helps repeat searchers and well-connected people); cache complete or partial BFS traversals, or precompute them offline into NoSQL; batch friend lookups per Person Server to cut machine hops; shard Person Servers by location (friends live close together); bidirectional BFS (from source and destination, merge); start from people with many friends to shorten degrees of separation; cap search by time or hops and ask the user whether to continue; a graph database or GraphQL would help if allowed.

---

## 6. Design a key-value cache for search queries

**Scope**: user search with cache hit; user search with cache miss; high availability.

**Assumptions**: uneven traffic (popular queries nearly always cached; need an expire/refresh strategy); fast lookups; low machine-to-machine latency; limited memory so decide what to keep; millions of cached queries; 10 M users; 10 B queries/month (4,000 req/s). Entry is 270 B (50 query + 20 title + 200 snippet), so 2.7 TB/month if all unique and stored.

**Flow**: Client, Web Server, Query API. Query API parses the query (remove markup, split terms, fix typos, normalize case, boolean form), checks the Memory Cache; on a hit, moves the entry to the front of the LRU list and returns it; on a miss, uses the Reverse Index Service and Document Service, then writes the result at the front of the LRU list.

**LRU implementation**: a hash table (`query` to node) for O(1) lookup plus a doubly linked list (head = most recent, tail = next to evict). `get` moves the node to the front; `set` updates in place or, when full, evicts the tail and removes it from the lookup map, then adds the new node at the front.

**When to refresh**: when page contents change, pages are added or removed, or rank changes. Simplest: a **TTL** (this is cache-aside).

**Scale (many machines)**: three options for a cache cluster: (a) each machine has its own cache (simple, low hit rate); (b) each machine has a full copy (simple, wastes memory); (c) **shard the cache** across machines using `machine = hash(query)`, ideally with consistent hashing (complex but best).

---

## 7. Design Amazon's sales rank by category

**Scope**: service calculates the past week's most popular products by category; user views them; high availability. *Out of scope*: the general e-commerce site.

**Assumptions**: uneven traffic; items can be in several categories but cannot change category; no subcategories; results updated hourly (popular products maybe more often); 10 M products; 1000 categories; 1 B transactions/month; 100 B reads/month (100:1). About 400 writes/s and 40,000 reads/s; 40 GB new data/month.

**Data**: raw Sales API logs go to an Object Store (S3). Log line: `timestamp, product_id, category_id, qty, total_price, seller_id, buyer_id`.

**Sales Rank Service**: a two-step **MapReduce**: (1) map filter to the past week and emit `((category, product), qty)`, reduce to sum; (2) map to `((category, total), product)` so the shuffle/sort does a **distributed sort**, then an identity reduce. Insert results into a `sales_rank` table (`id`, `category_id`, `total_sold`, `product_id`; indexes on id, category, product).

**Read flow**: Client, Web Server, Read API, SQL `sales_rank`. API: `GET /api/v1/popular?category_id=` returns ranked rows.

**Scale**: Analytics DB (Redshift/BigQuery), store only a limited time window in SQL, put hot rankings in a Memory Cache (40,000 reads/s; replicas alone may not absorb the misses), and use federation, sharding, denormalization, tuning or NoSQL for 400 writes/s.

---

## 8. Design a system that scales to millions of users on AWS

This is the template for **iterative scaling**. Loop: benchmark/load test, profile, address bottlenecks with trade-offs, repeat. AWS specifics are optional; the principles are general.

**Assumptions**: relational data needed; 1 to tens of millions of users; 10 M users, 1 B writes/month, 100 B reads/month (100:1), 1 KB/write. About 400 writes/s, 40,000 reads/s, 1 TB/month.

| Stage | Trigger (from benchmarks) | Changes | Trade-offs |
|---|---|---|---|
| **1-2 users** | none | Single EC2 box: web server + MySQL; scale vertically; Elastic IP; Route 53 DNS; open only ports 80, 443, and 22 (whitelisted IPs); monitor CPU, memory, IO, network | Vertical scaling gets expensive and has no redundancy or failover |
| **Users+** | DB eats memory and CPU; content fills disk | Static content (user files, JS, CSS, images, video) to S3; MySQL to a separate box or RDS (multi-AZ, encryption at rest); VPC with public subnet for the web server and private subnet for everything else; encrypt in transit and at rest | More complexity, more security surface, possibly higher AWS cost vs running it yourself |
| **Users++** | Web server bottlenecks at peak, downtime | Load balancer (ELB, or HAProxy active-active/passive across AZs) with SSL termination; multiple web servers across AZs; MySQL master-slave failover across AZs; separate web servers (reverse proxy) from application servers (independent scaling, read vs write API servers); CDN (CloudFront) | Apply only what the benchmarks justify |
| **Users+++** | Read-heavy (100:1), DB slow | Memory Cache (ElastiCache) for hot content and web-server sessions (makes web servers stateless so they can autoscale); first try tuning the MySQL cache; MySQL read replicas with load balancers in front; app logic splits reads and writes; more web and app servers | Cache invalidation; replication lag |
| **Users++++** | Traffic peaks in US business hours | Autoscaling groups per server type across AZs, min/max sizes, CloudWatch triggers (time of day, CPU, latency, network, custom); automate DevOps (Chef, Puppet, Ansible); monitoring at host, aggregate (LB stats), log analysis (CloudWatch, CloudTrail, Loggly, Splunk, Sumo), external (Pingdom, New Relic), incidents (PagerDuty), errors (Sentry) | Autoscaling adds complexity and scales with a lag |
| **Users+++++** | Approaching target scale | Keep a limited window of data in MySQL and the rest in Redshift; scale the cache for 40,000 reads/s; SQL scaling patterns (federation, sharding, denormalization, tuning) for 400 writes/s; move suitable data to NoSQL (DynamoDB); split application servers further; async with queues and workers (e.g. SQS; a photo app queues thumbnailing for workers on EC2 or Lambda that write to the Object Store and update the DB) | Eventual consistency, operational complexity |

---

## Cross-cutting patterns

These recur across the solutions. Reach for them first.

- **Object store for blobs** (S3): paste contents, media, raw logs. Keep metadata in a DB.
- **Memory cache in front of the DB** for hot reads and spikes; cache-aside by default.
- **Fan-out on write** for read-heavy feeds; **fan-in on read** for celebrity accounts; merge at serve time.
- **Queues + workers** for slow work: account extraction, notifications, indexing, thumbnails.
- **MapReduce over logs** for non-realtime analytics: hit counts, spending by category, sales rank, URL de-dup.
- **Data warehouse** (Redshift/BigQuery) for aggregates; keep only recent data in the OLTP DB.
- **Precompute and store results** (`sales_rank`, `monthly_spending`) rather than computing on read.
- **Priority queue / sorted set** (Redis) to order work (crawler).
- **Shard + lookup service** when data outgrows one machine (social graph, cache cluster).
- **TTL** as the simple answer to cache staleness.
- **Seed, then crowdsource** (Mint categories).
- Finish each design by saying: benchmark, profile, fix the next bottleneck, repeat.
