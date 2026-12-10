# Caching, edge, networking and APIs

Last reviewed: December 2026.

Open this when a design question touches caches, CDNs, DNS, load balancing, gateways, wire protocols, API contracts or rate limiting.

## Decision table

| Need | Default | Choose otherwise when |
|---|---|---|
| Shared cache | Managed Valkey or Redis-compatible, cache-aside | Need JSON, search or vectors: Redis. Plain KV only: Memcached |
| Stampede protection | Single-flight, soft + hard TTL, jitter | Very hot or slow keys: early refresh or leases |
| Hot key | Short-TTL in-process or client-side cache | Still overloaded: replicate the key |
| Eviction | LRU or LFU | Scans or lock contention: TinyLFU, S3-FIFO, SIEVE |
| Static assets | Content-hashed URL on a CDN | URL cannot change: short TTL + purge |
| Origin protection | Shield tier + request collapsing | Low traffic: skip the extra layer |
| DNS failover | Health-checked records, short TTL | Need faster than TTL: anycast or load balancer failover |
| Balancing | Least-request / power of two choices | Affinity: ring hash or Maglev |
| Kubernetes ingress | Gateway API | Existing controller meets needs and is maintained |
| Service mesh | None | Many services need mTLS and policy |
| Server push | SSE | Two-way: WebSocket. Datagrams: WebTransport |
| API style | REST + webhooks | Internal calls: gRPC. Varied clients: GraphQL |
| Pagination | Keyset cursor | Small admin tables needing page jumps: offset |
| Slow work | 202 + operation resource | Finishes in seconds: synchronous |
| Rate limit | Token bucket or GCRA | Very high scale: local limits + approximate global |

## Changed since the 2017 primer

- Stampedes, hot keys, cold-cache overload and invalidation races are now core caching topics.
- Redis changed licences and the Valkey fork is mainstream.
- CDNs add tiering, request collapsing, tag purge, stale serving and edge compute.
- Balancing adds power of two choices, Maglev, draining, outlier ejection and per-request gRPC balancing.
- Protocols add QUIC/HTTP/3, TLS 1.3, SSE and WebTransport.
- API design adds GraphQL, webhooks, cursors, idempotency, error models and overload control.

## Caching strategies

| Pattern | Use when | Cost / failure mode | Alternative |
|---|---|---|---|
| Cache-aside (side cache) | Default for read-heavy data that tolerates staleness | App owns fill and invalidation; misses cost extra round trips; races leave stale values | Read-through |
| Read-through (inline) | Many callers should share load logic | Cache is now in the dependency's availability path | Cache-aside |
| Write-through | Read-after-write matters | Slower writes; caches data never read; partial failure still needs handling | Delete-on-write |
| Write-behind | Write bursts, loss acceptable or a durable log backs the queue | Acknowledged writes can vanish; ordering and replay complexity | Queue + database |
| Refresh-ahead | Predictably hot keys | Wasted refreshes on cold keys; extra backend load | Early probabilistic refresh |

**Main systemic risk, bimodality:** a cold or flushed cache can multiply backend load. Test with the cache off, cap backend concurrency, shed excess, warm new nodes, avoid fleet-wide flushes.

## Cache failure modes

### Stampede (thundering herd)
A popular key expires and callers recompute it at once. Layer defences.

| Technique | What it does | Cost / failure mode |
|---|---|---|
| Single-flight / request coalescing | One fetch per key in flight; others wait | Followers inherit leader latency and errors; set timeouts. Per-process means one fetch per node |
| Probabilistic early refresh (XFetch) | Lock-free; refresh when `now - delta*beta*ln(rand) >= expiry`, delta = recompute time (unverified) | Extra backend work; needs recompute time stored; rarely read keys still expire |
| Soft TTL + hard TTL | One caller refreshes after soft TTL; keep serving until hard TTL if refresh fails | Bounded staleness; two timestamps to manage |
| `stale-while-revalidate`, `stale-if-error` | HTTP form of the same idea (RFC 5861) | Serves old content; support varies by cache |
| TTL jitter | Randomizes expiry so keys do not expire together | Less predictable freshness; does nothing for one hot key |
| Leases | Cache hands one missing client a token to refill; others wait; a delete voids the token so a stale set is rejected (unverified) | Protocol support and waiting logic required |

Never serve stale balances, inventory or permissions.

### Negative caching
- **What:** cache "not found" and errors under a separate, short TTL.
- **When:** lookups for missing items or a failing dependency would otherwise hit the backend every time.
- **Cost:** newly created objects look absent; a transient error persists for the TTL. Random missing keys can also fill the cache.
- **Alternative:** delete the negative entry on create; rate limit abusive lookups.

### Hot keys
Hash sharding spreads keys, not the traffic on one key. Detect by sampling accesses. Escalate in cost order:

| Mitigation | Cost |
|---|---|
| Short-TTL in-process cache | Weaker coherence across instances |
| Client-side caching with server invalidation: Redis tracks keys each client read and pushes invalidations; broadcast mode tracks prefixes to save server memory (unverified) | Poor for write-hot keys; lost invalidations require a TTL backstop |
| Replicate as `key#0..N-1`, read a random copy | Write amplification; copies can diverge |
| Read replicas | Replication lag; whole-shard memory cost |
| CDN collapsing (HTTP objects only) | Only for cacheable, shared responses |

### Multi-tier caching
Browser, CDN edge, shield, in-process, shared cache, database buffer pool. Worst-case staleness **adds up** across tiers unless purges propagate. Pick one invalidation source of truth, keep cache keys consistent and emit `Cache-Status` (RFC 9211). Add a tier only for a measured problem.

## Invalidation and consistency

| Method | Use when | Cost / failure mode |
|---|---|---|
| TTL only | Staleness up to TTL is fine | Stale until expiry; short TTLs raise load |
| Delete-on-write | Default with cache-aside | Race with slow fills; failed deletes leave stale data |
| Write-through | Read-after-write on cached data | Concurrent dual writes can reorder |
| Change-data-capture driven | Many writers or caches | Pipeline lag and another system to run |
| Versioned / content-hashed keys | Assets, immutable objects | Old entries occupy space; clients must learn the new key |
| Tag / surrogate-key purge | CDN objects sharing a source | Tagging discipline; purge is vendor-specific |

- **Classic race:** a reader loads the old value, a writer updates and invalidates, then the slow reader stores the old value, which sticks. Fix with version checks or leases, plus a TTL backstop. Version checks fail once the newer entry has been evicted.
- Prefer one ordered change stream, or delete after the database commit, over writing both stores.
- Bugs hide in error paths, such as failed invalidations.
- **Measure consistency:** Meta runs a checker that acts as a cache replica and rechecks mismatches later.
- Encrypt sensitive cached data.

## Cache products

| Option | Strength | Cost / caveat |
|---|---|---|
| Valkey | BSD-licensed Linux Foundation fork of Redis; broad cloud and distro support | Features diverge from Redis; verify client and command compatibility |
| Redis | Rich data types; bundles JSON, time series, query engine, vector sets (as of December 2026) | Licence terms need legal review; vendor performance claims need your benchmark |
| Memcached | Plain, mature KV with LRU | No replication or server-to-server traffic; client-side sharding (or proxy); few data types |
| Dragonfly | Multi-threaded, speaks Redis and Memcached protocols | Command coverage and licence limits (unverified); compare against a clustered baseline, not one process |

Licence changes are a risk; for portability, keep to common commands.

## Eviction

| Policy | Idea | Cost / weakness |
|---|---|---|
| LRU (Redis samples to approximate it) | Evict least recently used; good for skewed access | Scans flush useful data; exact LRU contends on locks |
| LFU (Redis: decaying probabilistic counter) | Evict least frequently used | Slow to adapt when popularity shifts; extra tuning |
| W-TinyLFU (Caffeine) | Small LRU window plus a frequency sketch that decides admission | More complex; sketch memory |
| S3-FIFO | Three FIFO queues; quickly drops one-hit items (unverified) | Newer, less widely built in |
| SIEVE | A hand sweeps a FIFO; a hit only sets a bit (unverified) | Can be weak on block-storage workloads (unverified) |

Replay your own trace. Common insight: demote new items quickly, promote lazily.

## HTTP caching and cache keys

- `s-maxage` targets shared caches; `CDN-Cache-Control` (RFC 9213) gives the CDN a separate policy; `Vary` splits entries.

| Content | Policy | Cost |
|---|---|---|
| Hashed assets | Long `max-age`, `immutable` | Mistakes persist; fix by changing the URL |
| Shared dynamic GETs | Short `s-maxage` + `stale-while-revalidate` | Bounded staleness |
| Personal data | `private, no-store` | Full origin load |

- **Cache key design decides hit ratio and safety.** Every added dimension (cookie, header, geo, device) lowers hit rate.
- **Cache poisoning** (unverified): an input outside the key (header, cookie, parser quirk) changes a response that is then served to others. **Cache deception** (unverified): tricking the cache into storing a private response. Key or strip every input that affects output.

## CDN and edge

| Technique | Use when | Cost / failure mode | Alternative |
|---|---|---|---|
| Pull CDN | Default for web content | First-request latency; origin spikes after purge | Push/upload for large, known catalogues |
| Tiered cache / shield | Many edge locations overwhelm the origin; only the upper tier calls it | Extra hop and often fees; shield placement matters | Direct edge-to-origin |
| Tag purge, soft purge | Invalidate related objects; soft purge marks stale to avoid an origin spike | Vendor-specific; soft purge briefly serves old content | Versioned URLs |
| Edge functions (lightweight) | URL rewrites, key normalization, token checks, redirects | Tight CPU, size and API limits | Origin middleware |
| Edge compute (isolates or heavier functions) | Auth, A/B, geo and bot logic | No dependable global in-memory state; far from single-region writes | Regional service |
| Edge image transforms | Serve AVIF/WebP and sizes from one master | Normalize `Accept` before keying or variants fragment (unverified) | Pre-generate variants |

- **Video (HLS/DASH):** cache multi-bitrate segments long and live manifests briefly; low-latency variants add partial segments and held playlist requests.
- Keep strongly consistent or write-heavy logic off the edge.

## DNS

| Technique | Use when | Cost / failure mode | Alternative |
|---|---|---|---|
| TTL strategy | Short on failover records, long on stable ones; lower before planned changes | Short TTL means more queries and resolver dependence; long TTL delays failover and recovery | Anycast |
| Health-checked failover | Regional or origin failover | Bounded by cached TTLs; bad health checks can drain good capacity | Load balancer failover |
| GeoDNS / latency routing | Send users to a nearby region | Judges by resolver location, so only approximate | Anycast |
| Anycast | One IP served from many sites; spreads DDoS | Needs BGP-level operations or a provider; route changes can move connections | DNS routing |

- Prefer health-check failover over editing records during an incident.

**DNS and configuration are failure domains.** AWS us-east-1 (October 2025): racing automation applied a stale DNS plan, cleanup removed it and DynamoDB's endpoint resolved to nothing. Cloudflare 1.1.1.1 (July 2025): a latent config error shipped without staged rollout. Fence automation with monotonic versions, stage config changes and keep repair paths independent.

## Load balancing

**L4** forwards connections: cheap, but blind to requests. **L7** routes by path and headers, at more CPU, latency and TLS-termination exposure.

| Algorithm | Use when | Cost / failure mode |
|---|---|---|
| Round robin / weighted random | Uniform work | Piles up on slow backends with variable work |
| Least requests | Variable request cost | A fast-failing backend looks idle; needs outlier detection |
| Power of two choices | Distributed balancers with stale load data: sample two, pick the lighter | Not globally optimal, by design avoids herding |
| Ring hash | Affinity (cache, session); about 1/N keys move on change | Uneven load; hot keys |
| Maglev | Affinity with better balance and fast table lookup | Somewhat more key movement; pair with connection tracking |

- **gRPC and HTTP/2 pin to one backend behind L4** because connections are long-lived. Use L7, client-side or lookaside balancing. Costs: proxy hop, or smarter clients to maintain.
- **Draining:** stop new work, send close/GOAWAY on long streams, wait, then kill. Cost: slower deploys; very long streams are still cut.
- **Slow start and outlier ejection** protect cold or sick backends. Cap ejection, or health checks can remove too much capacity.
- **Global:** anycast or latency DNS in front of regional L7. Pre-provision failover capacity, which costs money while idle.

## API gateway and service mesh

| Component | What / when | Cost | Alternative |
|---|---|---|---|
| API gateway | North-south: TLS, authentication, quotas, schema and size limits, WAF, inventory | Extra hop, central failure and config risk, logic creep | Load balancer + shared libraries |
| Kubernetes Gateway API | Standard ingress and routing resources | Migration effort; controller feature gaps | A maintained vendor controller |
| Sidecar mesh | East-west mTLS, identity, L7 policy | Proxy per pod: resources, latency, upgrades | Libraries or network policy |
| Ambient (sidecar-less) mesh, e.g. Istio | Per-node L4 proxy for mTLS; optional L7 waypoints | Newer model; shared node component; vendor builds may lag | Sidecars |

- Small systems need no mesh and little gateway.
- Split security: the gateway checks who the caller is and coarse scopes; the service checks object- and property-level access, which needs business data. Broken object-level authorization tops the 2023 OWASP API list.
- Validate internally generated config like user input and keep kill switches. A 2025 Cloudflare outage came from a generated feature file exceeding a hard-coded limit.

## Protocols

| Protocol | Use when | Cost / failure mode | Alternative |
|---|---|---|---|
| TCP + HTTP/1.1 | Simplicity, compatibility | One request at a time per connection in practice | HTTP/2 |
| HTTP/2 | Default multiplexing, gRPC | TCP head-of-line blocking; stream-reset DoS classes, so patch and cap streams | HTTP/3 |
| HTTP/3 (QUIC) | Lossy or mobile paths; connection migration; independent streams | UDP may be blocked, keep H2 fallback; more CPU; can trail H2 on very fast links (unverified) | HTTP/2 |
| TLS 1.3 | Always | 0-RTT data is replayable: allow only safe requests | Disable 0-RTT |
| gRPC | Typed internal RPC, streaming | Browsers need gRPC-web or Connect; L4 pinning; harder to inspect | REST |
| SSE | One-way server push, token streaming; resumes via `Last-Event-ID` | Text only, one direction; proxy buffering and idle timeouts | WebSocket |
| WebSocket | Two-way, low latency | Stateful: heartbeats, backoff reconnects, backpressure, pub/sub fan-out, deploy draining | SSE + POST |
| WebTransport | Streams and datagrams over HTTP/3 | Thin server support (unverified) | WebSocket |
| Raw UDP | Real-time media, games | You build ordering, reliability, congestion control | QUIC |

- Add jitter to reconnects or a restart produces a reconnect storm.
- Model Context Protocol's Streamable HTTP replaced HTTP+SSE; revision 2026-07-28 then removed protocol-level sessions, the GET stream and `Last-Event-ID` resumption (as of December 2026). Older revisions' sessions need sticky routing or an external store. Servers must validate `Origin`.

## API styles

| Style | Use when | Cost / failure mode | Alternative |
|---|---|---|---|
| REST | Public APIs; HTTP caching and tooling | Over- or under-fetching; many round trips | GraphQL |
| gRPC | Internal service calls | Browser support, binary debugging, schema workflow | REST; Connect (speaks gRPC, gRPC-web, own protocol) (unverified) |
| GraphQL | Varied clients and UIs | Expensive queries, harder HTTP caching, resolver N+1; require persisted-query allowlists and depth/cost limits | REST or backend-for-frontend |
| Federated GraphQL | Many teams own one graph | Gateway is critical; cross-service latency and schema coordination | Separate APIs |
| Webhooks | Notify other systems of events | At-least-once, out of order, receivers go down | Polling an event list |

**Webhook receiver rules:** verify the signature over the raw body, reject old timestamps, dedupe by event ID, acknowledge, then process asynchronously. Senders retry with backoff and offer replay. Standard Webhooks defines `webhook-id`, `webhook-timestamp`, `webhook-signature` with HMAC-SHA256 (unverified).

## API design for scale

| Technique | Use when | Cost / failure mode | Alternative |
|---|---|---|---|
| Keyset (cursor) pagination | Large or changing lists | No page jumps; needs a unique, indexed sort order | Offset: scans skipped rows and drifts under writes |
| Idempotency keys | Retried POSTs with side effects (payments, orders) | Storage and retention window; concurrency handling | Naturally idempotent PUT with client IDs |
| Problem details errors (RFC 9457) | Consistent machine-readable errors: `type`, `title`, `status`, `detail`, `instance` | Migration; can leak internals | Custom envelope |
| Additive evolution | Default versioning | Old fields linger | New major version: parallel maintenance |
| Dated version pinning (Stripe style) | Many long-lived external clients | A chain of response transforms to maintain | URL versions |
| Bulk endpoints | High per-item overhead | Partial failure; return per-item results, cap size, make items idempotent | Parallel single calls over HTTP/2 |
| Long-running operations | Work exceeds a request budget | State store, expiry, polling load | Webhook or SSE completion notice |

- Cursors are opaque and never grant authorization; re-check access on every page.
- Idempotency: record the key atomically before executing; replay the stored status and body for repeats; reject the same key with different parameters. Decide whether failures such as 500s are stored.

## Rate limiting and overload

| Algorithm | State per key | Use when | Cost / failure mode |
|---|---|---|---|
| Fixed window | One counter | Coarse quotas | Up to 2x burst at window boundary |
| Sliding log | Every timestamp | Exactness, low volume | Memory and CPU grow with traffic |
| Sliding window counter | Two counters | General API limits | Approximation (weights previous window) |
| Token bucket | Tokens, last time | Allow bursts up to capacity b at average rate r | Two parameters to tune; bursts reach backends |
| Leaky bucket | Queue or level | Smooth output rate | Adds queueing delay or drops bursts |
| GCRA | One timestamp | Token-bucket behaviour without a refill job | Less intuitive; use the store's clock |

- A Cloudflare sliding-window counter misjudged about 0.003% of 400M requests.

**Distributed limiting**

| Design | Cost |
|---|---|
| Atomic token bucket/GCRA script in Valkey/Redis | Round trip per request; hot tenants become hot keys; store outage |
| Local bucket per proxy or per location | Global limit only approximate |
| Local first, then global limit service (Envoy's two stages) | Two systems to configure |

- State fail-open or fail-closed. Dark-launch limits; keep a kill switch.
- Return 429 with `Retry-After` for a client over its limit, 503 for lack of capacity.
- **Limiting gives fairness; shedding protects survival.** Add concurrency limits and priority-based shedding, bound queue age, propagate deadlines, keep health checks prioritized and rejection cheap. Cost: some valid requests are refused.
- Retry at one layer only, with jittered backoff and a retry budget; layered retries multiply load.

## Interview one-liners

- A cache creates a second operating mode; test without it.
- Single-flight in, jitter out.
- Invalidate, and still set a TTL.
- Hashing cannot split a hot key.
- Versioned URLs beat purges.
- DNS failover is only as fast as cached TTLs.
- L4 sees connections; L7 sees requests.
- Two random choices avoid the herd.
- Drain before you kill.
- 429 means you; 503 means me.
- Same key, different payload: error.
- Gateway for who you are; service for what you may touch.

## Volatile facts (verify before quoting)

| Fact | As of | Source URL |
|---|---|---|
| Redis source-available (RSALv2/SSPLv1) from 7.4 (March 2024); AGPLv3 option added with Redis 8 (May 2025) | Dec 2026 | https://redis.io/blog/agplv3/ |
| Valkey: BSD-3, forked from Redis 7.2.4; 9.0 released Oct 2025; in RHEL 10 and Debian 13 | Dec 2026 | https://valkey.io/blog/ |
| Dragonfly under BSL 1.1; offering it as a managed service barred (unverified) | Dec 2026 | https://www.dragonflydb.io/docs/about/license |
| CloudFront Functions: JS, viewer events, sub-ms, 2 MB memory, 10 KB code, no body. Lambda@Edge: Node/Python, viewer and origin events, up to 30 s, body access | Dec 2026 | https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/edge-functions-choosing.html |
| Route 53 guidance: 60-120 s TTL for failover records, 1 hour to 1 day for stable ones | Dec 2026 | https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/best-practices-dns.html |
| ALB deregistration delay defaults to 300 s | Dec 2026 | https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-target-group-attributes.html |
| Community ingress-nginx retired March 2026; NGINX's own controllers are separate (unverified) | Dec 2026 | https://www.kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/ |
| Istio ambient GA since 1.24 (Nov 2024) | Nov 2024 | https://istio.io/latest/blog/2024/ambient-reaches-ga/ |
| Linkerd open source stopped publishing stable releases Feb 2024; vendors supply them (unverified) | Oct 2024 | https://linkerd.io/2024/10/23/making-linkerd-sustainable/ |
| HTTP/2 DoS: Rapid Reset, CVE-2023-44487; MadeYouReset, CVE-2025-8671 (unverified) | Oct 2023 | https://blog.cloudflare.com/technical-breakdown-http2-rapid-reset-ddos-attack/ |
| Cloudflare requests: 50% HTTP/2, 29% HTTP/1.x, 21% HTTP/3; post-quantum share of human traffic 52% | Dec 2025 | https://blog.cloudflare.com/radar-2025-year-in-review |
| Stripe v1 idempotency: stores first result including 500s, keys up to 255 chars, prunable after 24 h | Dec 2026 | https://docs.stripe.com/api/idempotent_requests |
| `Idempotency-Key` header is an IETF draft, not an RFC (unverified) | Nov 2026 | https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/ |
| `RateLimit` / `RateLimit-Policy` headers are an IETF draft | Nov 2026 | https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/ |

## Sources

- https://aws.amazon.com/builders-library/caching-challenges-and-strategies/
- https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/
- https://aws.amazon.com/builders-library/using-load-shedding-to-avoid-overload/
- https://www.rfc-editor.org/rfc/rfc9111.html
- https://www.rfc-editor.org/rfc/rfc9211.html
- https://www.rfc-editor.org/rfc/rfc9213
- https://www.rfc-editor.org/rfc/rfc5861
- https://www.rfc-editor.org/rfc/rfc9114.html
- https://www.rfc-editor.org/rfc/rfc9457.html
- https://en.wikipedia.org/wiki/Cache_stampede
- https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf
- https://redis.io/docs/latest/develop/reference/client-side-caching/
- https://www.fastly.com/documentation/guides/full-site-delivery/purging/purging-with-surrogate-keys/
- https://engineering.fb.com/2022/06/08/core-data/cache-made-consistent/
- https://www.theregister.com/2025/08/14/redis_redux/
- https://docs.memcached.org/
- https://github.com/dragonflydb/dragonfly
- https://redis.io/blog/redis-architecture-13-years-later/
- https://github.com/ben-manes/caffeine/wiki/Efficiency
- https://www.pdl.cmu.edu/PDL-FTP/Storage/FIFOqueues-SOSP23.pdf
- https://www.usenix.org/conference/nsdi24/presentation/zhang-yazhuo
- https://www.scs.stanford.edu/26wi-cs244c/proj/sieve_v_lru.pdf
- https://developers.cloudflare.com/cache/how-to/cache-keys/
- https://developers.cloudflare.com/workers/reference/how-workers-works/
- https://aws.amazon.com/about-aws/whats-new/2020/10/announcing-amazon-cloudfront-origin-shield
- https://portswigger.net/research/practical-web-cache-poisoning
- https://portswigger.net/research/web-cache-entanglement
- https://developer.apple.com/documentation/http-live-streaming/enabling-low-latency-http-live-streaming-hls
- https://blog.cloudflare.com/cloudflare-1-1-1-1-incident-on-july-14-2025
- https://aws.amazon.com/message/101925/
- https://grpc.io/blog/grpc-load-balancing/
- https://www.f5.com/company/blog/nginx/nginx-power-of-two-choices-load-balancing-algorithm
- https://research.google.com/pubs/archive/44824.pdf
- https://kubernetes.io/blog/2023/10/31/gateway-api-ga/
- https://blog.cloudflare.com/madeyoureset-an-http-2-vulnerability-thwarted-by-rapid-reset-mitigations
- https://blog.cloudflare.com/even-faster-connection-establishment-with-quic-0-rtt-resumption
- https://arxiv.org/abs/2310.09423
- https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http
- https://www.cncf.io/projects/connect-rpc/
- https://graphql.org/learn/security/
- https://github.com/standard-webhooks/standard-webhooks
- https://google.aip.dev/158
- https://use-the-index-luke.com/no-offset
- https://stripe.com/blog/api-versioning
- https://stripe.com/blog/rate-limiters
- https://blog.cloudflare.com/counting-things-a-lot-of-different-things/
- https://brandur.org/rate-limiting
- https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/other_features/global_rate_limiting
- https://api-security.owasp.org/editions/2023/en/0x11-t10
- https://blog.cloudflare.com/18-november-2025-outage/
