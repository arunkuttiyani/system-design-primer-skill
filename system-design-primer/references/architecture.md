# Architecture styles and cloud platforms

Last reviewed: December 2026.

Open this when choosing service boundaries, compute, scaling path, tenancy, platform or cost posture.

## Decision table

| Need | Default choice | Choose otherwise when |
|---|---|---|
| New product, small team | Modular monolith, managed Postgres and app platform | A part already has a distinct scaling, compliance or release need |
| Many teams, distinct domains | Domain-aligned services, one owning team each | Services always change together: merge them |
| Steady HTTP API, little ops capacity | Serverless containers | You need the Kubernetes API, GPU scheduling or custom networking: Kubernetes |
| Spiky traffic or event glue | Functions plus queues | Sustained high throughput or long-lived connections: containers or VMs |
| Long multi-step workflow | Durable execution | One async step: a plain queue and worker |
| Light logic close to global users | CDN plus edge functions | Heavy CPU, or many calls to a single-region database: run near the data |
| Relational OLTP | Multi-AZ managed Postgres | Beyond one writer, or multi-region writes: tenant shards or distributed SQL |
| Idle-heavy or per-tenant databases | Scale-to-zero database | Steady, latency-critical load: provisioned |
| SaaS tenancy | Pooled resources | Compliance, residency or very large tenant: silo that tenant or layer |
| Availability beyond Multi-AZ | Cells, then multi-region | SLA or regulation requires regional failover now |
| Bill growing fast | Measure unit cost, right-size, then commit | Large, steady load and ops skill: evaluate owned hardware |

## Monolith, modular monolith, microservices

| Style | What it is | Fits when | Costs and failure modes |
|---|---|---|---|
| Monolith | One deployable, one database | Prototype, one small team | Tangles over time; shared fate |
| Modular monolith | One deployable with enforced internal boundaries | Default for new products and small organisations | Boundaries rot unchecked; shared pipeline and fate |
| Domain-grouped services | Services clustered into domains behind gateways, with layering rules | Large service estates that have become hard to navigate | Gateways and layers add hops and governance work |
| Fine-grained microservices | A service and datastore per bounded context and team | Complex domain, many teams, independent release and scaling | Partial failure, distributed data, pipeline and on-call per service |

**Modular means enforced:** explicit public interfaces, no cross-module table access, dependency rules checked in CI (Packwerk, Spring Modulith). Folders alone are not a boundary.

**Start monolithic:** early boundaries are guesses, costly to move across services. The "microservice premium" (Fowler) pays off only when size, team count and independent evolution demand it.

**Split out a service only for a named reason:** different scaling shape, failure isolation, compliance or residency boundary, different runtime or hardware, or a separate team's release cadence.

**Signs that services are hurting:**
- One request crosses many services and teams to debug
- Releases need cross-team coordination (*distributed monolith*: lock-step deploys, shared database, deep synchronous chains)
- Network, serialisation or per-call pricing dominates latency or cost (*nano-services*)
- Shared libraries force lock-step upgrades; plumbing eats feature time

Remedies: merge by cohesion, add domain gateways, standardise the stack, or return to a modular monolith. Merging costs fault isolation and independent scaling.

**Evidence to cite**
- *Segment (2018):* a service and queue per destination caused head-of-line blocking, library drift and heavy upkeep. Merging 140+ services cut test runs from up to an hour to milliseconds, losing some fault isolation and cache effectiveness.
- *Amazon Prime Video (2023, secondary coverage, unverified):* collapsing a Step Functions plus Lambda monitoring pipeline into one process cut infrastructure cost by over 90%. The lesson is data locality and per-transition pricing, not "microservices are bad".

**Integration:** synchronous calls for answers needed now, events for facts others react to. Events cost duplicates, reordering and eventual consistency (use idempotent consumers and an outbox). If two things need one transaction, keep them together.

### Team boundaries (Conway's law)
Systems mirror how the organisation communicates, so design both together; treat team cognitive load as a limit on what one team owns (Team Topologies). Every service needs an owning team. Failure mode: boundaries calcify around an old org chart.

## Compute choices

Containers are a packaging unit; they do not oblige you to run Kubernetes.

| Option | You manage | Good for | Costs and failure modes |
|---|---|---|---|
| Virtual machines | OS, patching, scaling, deploys | Legacy or licensed software, special kernels or hardware, steady predictable load | Most operational work; slow to scale; idle capacity is billed; hand-edited servers drift |
| Serverless containers (Cloud Run, Fargate, Container Apps) | Image and config | Web and API services, workers | Unit-price premium at steady load; limits on networking, sidecars, hardware |
| Kubernetes (managed) | Workloads, policy, add-ons, upgrades | Many services and teams, AI/GPU scheduling, operators, hybrid or multi-cloud | Platform headcount; configuration sprawl; cluster-wide blast radius |
| Functions (Lambda, Azure Functions) | Code and triggers | Spiky or low traffic, webhooks, cron, queue consumers, prototypes | Cold starts, execution limits, per-request cost cliff |
| Edge isolates and Wasm (Workers, Fastly Compute) | Small code units | Routing, auth checks, personalisation, gateway logic | Tight CPU and memory limits; far from the data |

Prefer the option with the least to operate unless a constraint pushes back.

### VMs and Kubernetes
- **VMs:** use for control of the machine; reduce toil with immutable images, autoscaling groups and IaC.
- **Kubernetes** adds declarative scheduling, progressive rollout, service discovery and a common API. It charges for upgrades, node lifecycle, networking and mesh choices, policy, autoscaler tuning and observability.
- Avoid it for one product with a few HTTP services and no platform capacity. Also watch over-requested resources and cluster-wide config errors.
- Managed tiers (EKS Auto Mode, AKS Automatic) remove some node work, may add a fee, and leave workload ownership with you.

### Serverless traps
- Steady CPU-heavy traffic is usually cheaper on containers or committed instances; compute the break-even.
- Per-state-transition orchestration can cost more than the compute it coordinates.
- Cold starts compound along synchronous chains; warm minimum instances fix this but give up some scale-to-zero saving.
- Bursts exhaust database connections; add a pooler and cap concurrency.
- Longer functions need more concurrency at the same request rate (Little's law); raise queue visibility timeouts to match.

Per-session microVM sandboxes exist for untrusted or AI-generated code.

### Durable execution
The runtime checkpoints each step and replays after failure, so workflows pause for long periods without holding compute (Lambda durable functions, Step Functions, Azure Durable Functions, Temporal).
- Use for sagas, human approval and agent loops.
- Costs: code between steps must be deterministic; state and step counts are capped; in-flight runs complicate code changes; engine lock-in.
- Alternative: a queue plus a status column for one or two steps.

### Edge, Wasm and managed app platforms
- **Edge:** avoid heavy computation or chatty access to a single-region database; round trips erase the proximity gain. Wasm suits plug-ins and user-code sandboxes but is not yet a default service runtime.
- **App platforms (PaaS)** (Cloud Run, Container Apps, ECS Express Mode): image in; HTTPS, scaling and monitoring out. Costs: price premium, fewer knobs, and retirement risk (see Heroku and App Runner below). Keep an exit route through containers and Postgres.

## Staged scaling: 1 to 10M+ users

Replaces the 2017 AWS EC2 walkthrough. **User counts are illustrative heuristics, not sourced thresholds.** Advance on measured signals.

"Users" is not load. Assuming 1M daily users x 20 requests each, the average is about 230 requests per second; size for the peak, often several times that.

| Stage (rough) | Topology | Advance when | New costs |
|---|---|---|---|
| 0: 1 to ~1K | Managed app platform or serverless container, one managed Postgres, object storage plus CDN, managed auth | A single instance or a restart causes unacceptable downtime | Platform premium; cold starts if scaled to zero |
| 1: ~1K to 100K | Load balancer, 2+ stateless instances across zones, autoscaling, database with synchronous standby, queue and workers | Database reads, slow queries or search dominate latency | Idle standby; at-least-once jobs need idempotency |
| 2: ~100K to 1M | Managed cache, read replicas, search index, event stream and CDC, partitioned hot tables, a few justified services | One database writer, one deploy pipeline or one failure domain becomes the limit | Invalidation, replica lag, more pipelines to run |
| 3: 1M to 10M+ | Shards by tenant or user key (or distributed SQL), cells, event streaming, unit-cost tracking, multi-region only if required | Continue per cell and per shard | Routing layer, resharding, cross-shard queries, per-cell operations |

### Stage 0: ship it
- Do from day one: stateless app tier (sessions in the database, a shared store or signed tokens), uploads in object storage, infrastructure as code, automated backups with a tested restore, error tracking.
- Skip: Kubernetes, microservices, caches, multi-region.
- Cost: shared fate; a bad deploy or database outage takes everything down.

### Stage 1: remove single points of failure
- Add CDN caching for static and safely cacheable responses (a wrong cache key can leak one user's data to another).
- Move email, media processing and other deferrable work to a queue.
- Add telemetry, SLOs and alerts; pool database connections.
- Add a cache or replica only after measurement shows the need.

### Stage 2: take load off the primary database
Work in this order, stopping when the target is met:
1. Fix queries and indexes (cheap; indexes slow writes).
2. Scale the database vertically (hard ceiling).
3. Cache hot reads (staleness, stampedes on expiry).
4. Add read replicas (replication lag breaks read-your-writes unless routed).
5. Move search, analytics and blobs to fit-for-purpose stores (copies must be kept in sync).
6. Partition large tables; split out a domain's data (loses cross-domain joins and transactions).

Enforce module boundaries now, so later extraction is cheap.

### Stage 3: scale writes and limit blast radius
- **Shard** on the key most queries carry. Cost: hot keys, cross-shard transactions and uniqueness, painful resharding.
- **Distributed SQL** (Aurora DSQL is one example): less manual sharding. Cost: write latency across regions, isolation may be weaker than serializable (DSQL offers snapshot isolation), and "Postgres-compatible" may mean a subset. Test the features you use.
- **Multi-region:** only for SLA, residency or latency needs. Cost: duplicated spend, consistency conflicts, failover that needs rehearsal. Alternative: multi-AZ plus tested backups copied to another region.

**At every stage:** immutable deploys, timeouts, jittered retries, backpressure and circuit breakers.

## Cells and blast radius

**What:** run several complete, independent copies of the stack, each serving a slice of tenants or users, behind a thin router. A cell can be a zone, or a shard-sized stack.

**Use when** one failure or bad deploy hitting everyone is unacceptable. Slack made each availability zone a cell after a gray failure (partial, hard-to-detect degradation), so traffic can be drained from a bad zone.

**Costs:** a critical router, thinner capacity, multiplied deploys and monitoring, awkward cross-cell features. Alternative: one stack with staged rollouts and per-tenant limits.

**Outage lessons (AWS us-east-1, Oct 2025; Cloudflare, Nov 2025):** failures cascade through control-plane dependencies, recovery can congest itself, and an oversized generated config file can crash a fleet. Validate internal config like user input, degrade rather than crash, rate-limit automated failover.

## Multi-tenancy

| Model | What is shared | Use for | Costs |
|---|---|---|---|
| Silo | Onboarding, identity, operations only; resources dedicated | Regulated, residency-bound or very large tenants | Highest cost; fleet management and upgrades multiply |
| Pool | Compute and data | The long tail; cheapest and most agile | Weakest isolation; noisy neighbours; one bug can expose many tenants |
| Bridge | Mixed per service or layer | Most real SaaS | Two operating modes to build and test |

Price tiers can map to isolation level.

**Noisy neighbours:** per-tenant rate limits, quotas, concurrency caps and statement timeouts; separate queues or workers for large tenants; fair queuing; shuffle sharding (give each tenant a small random subset of workers so one bad tenant affects few others); per-tenant cost attribution. Cost: tuning limits and idle dedicated capacity.

**Tenant sharding:**
- Make tenant ID part of every key from the start; it is cheap early and expensive later.
- Use many logical shards mapped onto fewer hosts, plus a tenant-to-shard (or cell) directory. Cost: the directory is a critical dependency.
- Notion (2021) moved to 480 logical shards on 32 Postgres databases by workspace ID using double writes, backfill, dark reads and a short cutover; it wished it had started sooner.
- Failure modes: cross-tenant leakage (enforce with row-level security or scoped credentials, not only application filters), hot tenants, tenant moves, cross-shard uniqueness.

## Platform engineering and IaC

**Platform as a product:** self-service APIs and "golden paths" (supported ways to ship) over managed services. Build only what providers do not supply, start with a few willing teams, avoid mandates.
- Costs: premature platform team, a ticket queue labelled a platform, workarounds around mandates.
- Small organisations: a service template and shared CI pipeline are enough.

**Infrastructure as code** (Terraform/OpenTofu, Pulumi, CDK): reviewed, repeatable changes, drift detection, immutable infrastructure.
- Costs: state files (which may hold secrets), module upkeep, and one bad apply can destroy much. Split state by blast radius.

## Cost-aware design

Treat cost as a non-functional requirement. Track a **unit cost** (per tenant, user, request or GB) next to latency and availability.

| Driver | Design response | Cost of the response |
|---|---|---|
| Internet egress (inbound is free) | CDN, compression, smaller payloads | Cache invalidation; CPU |
| Cross-AZ and cross-region traffic | Zone-aware routing, batching, fewer chatty boundary calls | Uneven load; weaker redundancy if over-pinned |
| NAT gateway hourly and per-GB charges | Private endpoints to cloud services | More endpoints to manage; some carry their own charges |
| Over-provisioning | Right-size requests, autoscale, Arm processors | Less headroom; porting and testing effort |
| Idle environments and small databases | Scale-to-zero | Cold start or resume delay; clients must retry |
| Steady baseline | Commitment discounts | Locked spend if load or design changes |
| Logs, old data, AI inference | Sampling, tiering, deletion, caching | Lost detail; retrieval delay |

**Repatriation.** 37signals (as of Oct 2024) bought about $700k of servers and cut its yearly cloud bill from about $3.2M to $1.3M, but already had data centre space and notes cloud suits early or spiky workloads. Costs: capital, capacity planning, hardware failure, on-call. Compare commitment discounts first.

## Well-Architected pillars as a review checklist

Name one decision and one trade-off per pillar; pillars conflict.

| Pillar | Ask | Typical tension |
|---|---|---|
| Operational excellence | How is it deployed, observed, rolled back? Who is paged? | Process versus speed |
| Security (with privacy, compliance) | Who can reach what? Is tenant data isolated? Are account-level controls in place first? | Friction, latency |
| Reliability | What are the SLOs, failure domains, recovery objectives, last restore test? | Cost of redundancy |
| Performance efficiency | What is the first bottleneck at 10x? | Complexity, cost |
| Cost optimisation | What is the unit cost and its main driver? | Headroom |
| Sustainability | Utilisation? Can batch work move to a cleaner time or region? Can data be deleted? | Latency, residency |

AWS lists these six; Google Cloud adds an AI/ML perspective; Azure has five, without sustainability.

## Build vs buy and lock-in

- Buy managed services for undifferentiated work; build where it differentiates or scale flips the economics. Count on-call, upgrades and hiring on both sides.
- Managed costs: price premium, quotas, less control, vendor outages and retirement. Self-run costs: engineering time and expertise.
- Price lock-in as **switching cost x likelihood of switching**, against the unique value gained (Hohpe). Open source mainly reduces vendor lock-in, not every kind.
- Cheap portability: containers, Postgres, OpenTelemetry, S3-style APIs, IaC, business logic outside proprietary glue.
- Elaborate multi-cloud often costs more than it saves.

## Changed since the 2017 primer

- Modular monolith first; microservices are not the assumed destination.
- Start on a managed container or function platform, not EC2 + ELB + RDS.
- Scale-to-zero, distributed SQL, durable execution and edge compute are ordinary options.
- Cells, config safety, multi-tenancy, platform engineering and cost are design inputs.

## Interview one-liners

- "Monolith first, modular always, microservices on evidence."
- "A microservice buys independent deploys and costs a network hop, a datastore, a pipeline and an on-call rotation."
- "Serverless is cheap when idle or spiky; at steady load, do the break-even."
- "Tenant ID is the shard key, the cell limits the blast radius, isolation level is a pricing tier."
- "Treat generated config like user input."

Answer shape: clarify scale, tenancy, SLOs and team size; start simple; name the first bottleneck; state cost drivers, failure domains, build vs buy, trade-offs.

## Volatile facts (verify before quoting)

| Fact | As of | Source URL |
|---|---|---|
| Lambda: 30-minute timeout (previously 15) | Nov 2026 | https://www.infoq.com/news/2026/11/aws-lambda-30-minute-timeout/ |
| Lambda: up to 10,240 MB (1,769 MB = 1 vCPU); default 1,000 concurrent executions per Region; payload 6 MB sync, 200 MB streamed, 1 MB async; 10 GB images | Dec 2026 | https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html |
| Lambda durable functions: waits up to a year without compute charge (unverified) | Dec 2025 | https://aws.amazon.com/about-aws/whats-new/2025/12/lambda-durable-multi-step-applications-ai-workflows |
| Cloud Run: 60-minute request timeout, 1,000 concurrent requests, 8 vCPU / 32 GiB per instance | Dec 2026 | https://docs.cloud.google.com/run/quotas |
| Cloudflare Workers paid: CPU 30 s default, 5 min max; 128 MB per isolate; 1 s startup | Dec 2026 | https://developers.cloudflare.com/workers/platform/limits/ |
| Heroku in "sustaining engineering"; new enterprise contracts limited | Feb 2026 | https://www.heroku.com/blog/an-update-on-heroku/ |
| AWS App Runner closed to new customers 30 April 2026 (unverified) | Dec 2026 | https://docs.aws.amazon.com/apprunner/latest/dg/apprunner-availability-change.html |
| Aurora Serverless v2 can auto-pause to zero capacity (unverified) | Nov 2024 | https://aws.amazon.com/about-aws/whats-new/2024/11/amazon-aurora-serverless-v2-scaling-zero-capacity |
| Aurora DSQL: PostgreSQL 16-compatible subset; design targets 99.99% single-region, 99.999% multi-region | Dec 2026 | https://docs.aws.amazon.com/aurora-dsql/latest/userguide/what-is-aurora-dsql.html |
| AWS internet egress: 100 GB/month free (1 TB via CloudFront) | Dec 2026 | https://aws.amazon.com/blogs/architecture/overview-of-data-transfer-costs-for-common-architectures/ |
| Cross-AZ typically $0.01/GB each side; varies (third party, unverified) | 2026 | https://spendark.com/blog/aws-data-transfer-cost/ |
| NAT gateway example (Ohio): $0.045/hour and $0.045/GB | Dec 2026 | https://aws.amazon.com/vpc/pricing/ |
| AWS waives exit transfer fees for eligible movers; non-EU customers get 180 days | Oct 2026 | https://aws.amazon.com/blogs/aws/free-data-transfer-out-to-internet-when-moving-out-of-aws/ |
| AWS Well-Architected pillar papers merged into one framework document | 16 Nov 2026 | https://docs.aws.amazon.com/wellarchitected/latest/framework/release-notes.html |

## Sources

Architecture style and teams
- https://martinfowler.com/bliki/MonolithFirst.html
- https://martinfowler.com/bliki/MicroservicePremium.html
- https://www.twilio.com/en-us/blog/developers/best-practices/goodbye-microservices
- https://www.networkworld.com/article/972298/6-lessons-from-the-amazon-prime-video-serverless-vs-monolith-flap.html
- https://spring.io/projects/spring-modulith
- https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/microservices
- https://teamtopologies.com/key-concepts

Compute and platforms
- https://learn.microsoft.com/en-us/azure/architecture/microservices/design/compute-options
- https://aws.amazon.com/eks/auto-mode/
- https://docs.aws.amazon.com/AmazonECS/latest/developerguide/express-service-overview.html
- https://aws.amazon.com/about-aws/whats-new/2026/06/aws-lambda-microvms
- https://tag-app-delivery.cncf.io/whitepapers/platforms/

Scale, tenancy, resilience
- https://docs.cloud.google.com/architecture/scalable-and-resilient-apps
- https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/silo-pool-and-bridge-models.html
- https://www.notion.com/blog/sharding-postgres-at-notion
- https://docs.aws.amazon.com/wellarchitected/latest/reducing-scope-of-impact-with-cell-based-architecture/reducing-scope-of-impact-with-cell-based-architecture.html
- https://slack.engineering/slacks-migration-to-a-cellular-architecture/
- https://aws.amazon.com/message/101925/
- https://blog.cloudflare.com/18-november-2025-outage/

Cost, frameworks, lock-in
- https://www.finops.org/framework/
- https://docs.cloud.google.com/architecture/framework
- https://learn.microsoft.com/en-us/azure/well-architected/pillars
- https://martinfowler.com/articles/oss-lockin.html
- https://world.hey.com/dhh/our-cloud-exit-savings-will-now-top-ten-million-over-five-years-c7d9b5bd
