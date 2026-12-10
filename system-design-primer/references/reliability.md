# Reliability, observability and deployment

Last reviewed: December 2026.

Open this when a design must set availability targets, survive failure or overload, plan disaster recovery, ship changes safely, or be operated.

## Decision table

| Need | Default | Otherwise |
|---|---|---|
| Availability target | SLO per user journey plus error budget | Freshness or correctness SLOs for pipelines |
| Zone loss | 3 AZs, each at most about 66% used | 2 AZs need 100% spare |
| Region loss | Warm standby, async replication, scripted manual failover | Backup/restore if cheap; active-active for near-zero RTO; synchronous store for zero RPO |
| Flaky dependency | Timeout, one-layer jittered retry, budget | Breaker if budgets are not enough |
| Slow fan-out tail | Hedge after about p95 | Never non-idempotent or under overload |
| Overload | Priority shedding, bounded queues, deadlines | Adaptive concurrency if capacity varies |
| Blast radius | Staged deploys per AZ | Cells, shuffle sharding when one tenant or bug could take out everyone |
| Releases | Canary, waves, bake, auto-rollback | Blue/green for fast switch-back |
| Schema change | Expand, migrate, contract | One step only if downtime is acceptable |
| Predictable peaks | Scheduled or predictive scaling plus headroom | Reactive alone for smooth load |
| Alerting | Multiwindow burn rate | Failure counts and probes at low traffic |

## SLOs and error budgets

List critical user journeys (search, check out). For each, specify the outcome users care about (the SLI), then choose how to measure it: server logs, synthetic probes or client instrumentation.

- Request services: availability, latency, quality. Pipelines: freshness, correctness, coverage. Storage: durability.
- Prefer good/total requests to uptime minutes. Use a rolling window (about four weeks) and several latency thresholds.
- Never target 100%: it is unattainable and blocks change.
- Error budget = 1 - SLO. Product, dev and operations agree in advance what happens when it is spent (reliability work, release freeze, escalation).

**Burn rate** = error rate / (1 - SLO). Google SRE starting points for a 30-day window:

| Action | Long / short window | Burn rate | Budget consumed |
|---|---|---|---|
| Page | 1 h / 5 min | 14.4 | 2% |
| Page | 6 h / 30 min | 6 | 5% |
| Ticket | 3 d / 6 h | 1 | 10% |

Fire only when both windows exceed the threshold; the short one resets the alert quickly.

**Costs:** noisy at low traffic; an SLO tighter than hard dependencies allow cannot be met; an unenforced policy does nothing.

## Availability math

| Structure | Formula | Example |
|---|---|---|
| Serial | multiply | five hard dependencies at 99.9% give about 99.5% |
| Redundant, independent | 1 - (1-a)^n | two 99% copies give 99.99% |
| With common mode | about 1 - (p_common + p_indep^n) | p_common of 0.1% caps those copies near 99.89% |

Downtime per year: 99.9% is about 8.8 h, 99.99% about 52.6 min, 99.999% about 5.3 min.

- A dependency you can run without (soft) leaves the serial product.
- **Correlated failure usually dominates.** Sources: same deploy or config push, shared control plane or identity, poison input, synchronized timers, one region. Counter with isolation, cells, rate limits on operational tools, shuffle sharding and jitter.
- Count redundancy in units of failure: ten instances in one AZ are not independent. Needing 10, 3 AZs of 5 (15 total) survive an AZ loss more cheaply than 2 AZs of 10 (20).
- Through N regional services across 3 AZs, a request avoids an impaired AZ with probability about (2/3)^N; AZ-aligned chains stay at 2/3.

**Cost:** spares give diminishing returns, and failover machinery can itself lower availability.

## Timeouts, retries, deadlines, hedging

**Timeouts** go on every remote call. Pick a tolerable false-timeout rate and use that downstream percentile (0.1% means p99.9), padded if p99.9 is close to p50. Check what the timer covers: TLS handshakes can break a tight one. Too short causes false failures; too long ties up resources.

**Deadlines** are set at the edge and propagated as remaining time, minus network slack. Check before each stage, propagate cancellation, drop expired work on dequeue. A few percent of requests hung on long deadlines can hold every thread.

**Retries**
- Only retryable errors on idempotent operations (or with idempotency keys).
- Capped exponential backoff with jitter; jitter cron jobs and TTLs too.
- Retry at **one layer**. Three attempts at each of five layers is 3^5 = 243x load.
- Cap with a **retry budget** (token bucket): successes refill slowly, failures drain, retries stop when low.
- Signal overload with a distinct status so clients back off. Alarm on retry rate.
- Cost: extra load exactly when the dependency is weakest. Alternative: fail fast and let the end caller decide.

**Hedged requests.** If 1% of server responses are slow, a request waiting on 100 servers is slow about 63% of the time. For idempotent reads, send a second copy after about the p95 latency, take the first answer and cancel the other; extra load stays around 5%. Cost: needs cancellation, and a general slowdown can double load unless budgeted or disabled.

## Breakers, bulkheads, health checks, fallbacks

| Technique | Use | Costs and failure modes | Alternative |
|---|---|---|---|
| Circuit breaker | Fail fast past an error threshold; probe half-open with jitter | Hard-to-test second mode, can slow recovery; coarse scope blocks healthy shards | Retry budget |
| Bulkheads | Separate pools per dependency or tenant class | Lower utilization, more tuning | Quotas, cells |
| Shallow health check | Liveness and local checks auto-remove hosts | Misses gray failures; a fast-failing host can "black hole" traffic | Outlier detection on real requests |
| Deep health check | Verify dependencies | A shared dependency failure ejects the fleet; slow overloaded hosts get removed, loading the rest | Rate-limited central decisions; fail open if all look unhealthy |
| Fallback | Alternate path on failure | Rarely exercised; cache-to-database fallback can turn partial outage into total | Harden primary, push data ahead, run both paths always |

## Overload: shedding, admission control, degradation

Overload is the most common cause of cascading failure. Measure **goodput** (successful and fast enough), which should stay flat as offered load passes capacity. Load-test well beyond that point.

**Shedding and admission control**
- Reject early, before expensive work.
- Prioritize health checks, "finish" calls over "start" calls, in-quota clients over over-quota.
- Bound queue length and wait, drop stale work, consider LIFO under backlog.
- Costs: deliberate errors; priorities to maintain; fast rejects flatter latency (exclude them); shedding below the autoscaling CPU target can stop scale-out and hide lost AZ headroom.

**Adaptive concurrency** limits in-flight requests (Little's law) instead of request rate, tuning the limit from observed latency, TCP-style. Limits can be partitioned (say 90% live, 10% batch). Examples: Netflix concurrency-limits, Envoy's filter. Costs: must see all the traffic it governs; subtle tuning; latency probing can cause brief rejections. Static limits suit stable, known capacity.

**Graceful degradation:** cheaper ranking, stale or partial data, features off. Decide per component whether to fail open, closed or stale. Cost: extra paths that rot unless exercised. For caches that carry capacity, not just latency, ramp traffic slowly after a restart.

## Metastable failure

A trigger pushes the system into a bad state that a feedback loop sustains **after the trigger is gone**: servers stay busy while goodput collapses.

| Sustaining loop | Break it with |
|---|---|
| Timeouts cause retries, causing more timeouts | Budgets, backoff, deadlines |
| Cache misses overload the database so the cache cannot refill | Shedding, request coalescing, ramp |
| Backlog outlives client patience, wasting work | Drop expired work, bound queues |
| Instances die or are ejected, loading survivors | Headroom, fail-open checks |
| Reconnect or restart storm | Jitter, client backoff, admission control |

Monitor the loop (queue age, retry ratio, goodput), keep a manual pressure valve (block clients, drain, disable features) and ramp recovery gradually. Cost: headroom and valves mostly sit idle. Fixing only the trigger will not end the outage.

## Cells, shuffle sharding, static stability

**Cells** are independent full-stack copies, each owning some partition keys, behind a thin router, with no synchronous cross-cell calls and one-cell-at-a-time deploys. An AZ can be a cell, drained by changing edge weights.
- Use when blast radius matters more than efficiency, or one stack nears its limits.
- Costs: a critical router (keep it simple), fragmented capacity, harder cross-cell queries and rebalancing.

**Shuffle sharding** gives each tenant a random subset of workers. With 8 workers and 2 each there are 28 combinations, so a poison tenant fully overlaps about 1/28 of them, against 1/4 with four fixed shards. Larger pools do far better.
- Costs: clients must retry across their shard; harder debugging; partial overlap still degrades neighbors; awkward for stateful data. Alternative: fixed shards, or dedicated capacity for big tenants.

**Static stability:** survive an impairment **without changing anything**. Control planes create and modify; data planes serve and are simpler and more available, so recover using data planes only.
- To lose one of N AZs without scaling, size each for L/(N-1): 50% over-provision with 3 AZs, 100% with 2.
- Deploy zonal resources (such as NAT gateways) per AZ.
- Cost: idle capacity. Scaling on failure is cheaper but needs the control plane and spare capacity at the worst moment.

## Multi-AZ, multi-region, disaster recovery

**Default to multi-AZ.** Go multi-region for regional disasters, regulation, user latency, or a target one region cannot meet. **RTO** is time to restore service; **RPO** is the data-loss window. Set both per data tier.

Multi-AZ is not disaster recovery: zones in one metro share regional risk. In March 2026, drone strikes impaired two of three AZs in AWS's UAE region (press report). Choose a legally permitted recovery location in advance.

| Strategy | Standing by | Recovery | Costs and risks |
|---|---|---|---|
| Backup and restore | Backups, infrastructure as code | Slowest; RPO = backup interval | Control-plane dependent; often unrehearsed |
| Pilot light | Live data, servers off | Faster | Must be switched on; capacity may be short |
| Warm standby | Small working stack | Faster still | Idle cost; scale-up under pressure |
| Active-active / hot standby | Full capacity | Near zero | Highest cost; conflicts or latency; corruption replicates |

**Write patterns:** write-global (one writer, promote on failure; remote writes are slow), write-partitioned (home region per key; routing and re-homing complexity), write-local (write anywhere, resolve conflicts; last-writer-wins silently drops updates). Asynchronous replication gives RPO = lag; synchronous gives RPO zero but adds cross-region write latency and needs a quorum.

**Failover**
- Be wary of automatic regional failover: a false one costs downtime and data. Script it, trigger by hand.
- Switch through data-plane controls (health checks, pre-built routing controls), not DNS record or traffic-dial edits.
- Pre-provision capacity and quotas in survivors; rehearse failover **and fail-back**.
- Map hidden global dependencies: identity, tokens, DNS, support tooling.

**Backups still matter:** replication copies bugs and deletions. Keep point-in-time and isolated backups and soft delete, and test bulk and per-tenant restore. Cost: storage and drill time.

## Safe deploys

**Waves.** Amazon's example: pre-production; one-box (about 10% of a zone's or region's traffic, own alarms); batches of at most about a third; low-traffic region first; one AZ or cell at a time; bake at least 1 h after one-box and 12 h after the first regional wave; about 4-5 business days in all; auto-rollback on alarm.

| Technique | Use | Costs and failure modes |
|---|---|---|
| Canary | Compare a slice with a **concurrent** control on a few user-visible metrics | Noise at low traffic; slow leaks escape short bakes |
| Blue/green | Fast switch and rollback | Duplicate capacity; shared database is not rolled back; everyone moves at once |
| Progressive delivery | Cohort rings with metric-gated promotion | Slower; needs trustworthy metrics |
| Feature flags | Separate deploy from release; risky paths default off; cache last values | Flag debt; flag service is itself config; untested kill switches |

- **Config and data are deployments.** Validate at producer and consumer (schema, size, range), including internal files; stage with health gates; keep last known good; never crash on a bad file. Cost: slower propagation, so keep a gated emergency path.
- **Rollback:** each release stays compatible with the previous one; rehearse; flag irreversible changes.
- **Destructive automation:** typed IDs, dry run, scope caps, soft delete, staged execution. Ambiguous input must never mean "all". Cost: slower operations.

## Schema migrations: expand, migrate, contract

1. **Expand:** add the new shape beside the old.
2. **Dual-write** both.
3. **Backfill**, throttled and resumable.
4. **Verify** with shadow reads.
5. **Switch** reads, then writes.
6. **Contract:** remove the old shape later.

Never rename or drop in one step. **Costs:** several releases and extra storage; non-atomic dual writes diverge (use one transaction or change data capture, then reconcile); backfills can overload the primary; contract is irreversible. Alternative: a maintenance window.

## Capacity and autoscaling

- **Reactive** (such as Kubernetes HPA): replicas = ceil(current replicas x current metric / target). Always trails demand.
- **Predictive or scheduled:** cycles, launches, slow-starting apps. Forecasts can be wrong, so keep reactive as backstop.
- Headroom is about growth rate x scale-up lag (detect, provision, warm). Faster spikes need static headroom and shedding.
- Scale on saturation (concurrency, queue depth), not only CPU.
- N+1 or N+2 at the failure unit; N+2 if repair is slow. Idle spares cost money.
- Check quotas, file descriptors and connection limits, including in the DR region.
- Autoscaling can fail in a surge when the provisioner hits its own limits. Load-test provisioning; pause scale-down during incidents.

## Observability

| Signal | Answers | Costs and limits |
|---|---|---|
| Metrics | Healthy? SLOs, alerts | Cheap until labels multiply |
| Logs | What exactly happened? | Storage volume |
| Traces | Where did time go? | Context propagation; sampling loses data |
| Profiles | Which code burns resources? | Less mature tooling |

- Instrument with OpenTelemetry. eBPF auto-instrumentation gives request metrics and traces without code changes, but no business attributes.
- Golden signals: latency, traffic, errors, saturation. RED (rate, errors, duration) for services; USE (utilization, saturation, errors) for resources. Add retry ratio, queue age, shed count, deploy markers.
- **Cardinality:** each label combination is a time series. Never label metrics with user IDs, emails or other unbounded values; use traces or logs.
- **Sampling:** head is cheap but may drop error traces; tail keeps errors and slow traces but is stateful, costly and needs the whole trace in one place. **Exemplars** link metrics to trace IDs.
- **Independence:** monitoring, status and recovery tools must not depend on what they watch. Add outside-in probes; the price is a second stack or vendor.

## Incident practice

- **Declare early:** a second team is needed, users see it, or an hour of focused work has not solved it.
- **Roles:** incident commander, operations (the only group changing the system), communications, planning; a live document and explicit handoffs. Too heavy for tiny incidents.
- **Mitigate before diagnosing:** roll back, drain, flip a flag, shed, freeze config. This can destroy evidence.
- Page only on urgent, actionable, user-visible symptoms; noisy paging burns out responders.
- **Blameless postmortems** with preset triggers, wide sharing and owned actions. Without follow-through they are paperwork.
- **Chaos experiments:** state a steady-state hypothesis, inject realistic faults, limit blast radius, set stop conditions, automate. They can cause real impact; do not run one you know will fail.
- **Game days** rehearse command, communications and break-glass access. They cost engineer time.

## Lessons from real outages

| Incident | What went wrong | Lesson |
|---|---|---|
| AWS, Oct 2025 | DNS automation race applied a stale plan, emptied a record, cascaded | Fence automation; reject empty plans |
| Cloudflare, Nov 2025 | Oversized generated config file crashed the proxy | Validate and stage internal files |
| Cloudflare, Dec 2025 | Instant global config change hit a kill-switch bug | Health-gate all config |
| Google Cloud, Jun 2025 | Unflagged code, blank fields replicated globally; crash loops and restart overload | Flag-gate; replicate incrementally; back off |
| CrowdStrike, Jul 2024 | Unstaged content update, field mismatch, no bounds check | Content is code: fuzz and canary |
| Meta, Oct 2021 | Command cut the backbone and DNS; tools affected | Out-of-band access |
| Atlassian, Apr 2022 | Script given the wrong ID type deleted sites | Typed IDs, soft delete, bulk restore |
| Roblox, Oct 2021 | Service-discovery contention; telemetry depended on it | Break circular dependencies |
| GitHub, Oct 2026 | Stale routing manager sent writes to retired servers | Validate routing; test failover |

**Patterns:** config pushes lack code-grade gates; tools share fate with the system; error paths are untested; recovery overloads itself; global dependencies defeat regional isolation.

## Operational readiness checklist

- [ ] SLOs, error budget policy, burn-rate alerts
- [ ] Per dependency: hard or soft, timeout, retry, degraded mode
- [ ] Deadlines, idempotency, retry budgets
- [ ] Shedding tested past saturation
- [ ] Isolation across AZs, cells or tenants
- [ ] N+1/N+2 headroom, scaling lag, quotas
- [ ] RTO/RPO per data tier, failover and fail-back
- [ ] Isolated backups, tested restore
- [ ] Progressive rollout and rollback for code, config, data
- [ ] Expand/contract migrations
- [ ] Telemetry, independent monitoring, safe health checks
- [ ] Chaos tests and game days
- [ ] On-call, incident roles, runbooks, postmortems
- [ ] Guardrails on destructive automation

## Changed since the 2017 primer

- Nines alone gave way to SLIs, SLOs and error budgets.
- Parallel availability math needs a correlated-failure caveat.
- Fail-over means rehearsed, data-plane recovery, not just heartbeat and promote.
- Retry budgets, deadlines, shedding, metastability, cells and static stability are expected vocabulary.
- Config safety, observability and incident practice belong in design answers.
- Multi-AZ is the default; multi-region is deliberate.

## Interview one-liners

- "Availability multiplies down a dependency chain."
- "Redundancy without independence is decoration."
- "Retries are selfish: one layer, jittered, budgeted."
- "The trigger can vanish while the loop remains."
- "A fallback you never run is a latent bug."
- "Config is code with a bigger blast radius."
- "A DR plan is a hypothesis until exercised."

## Volatile facts (verify before quoting)

| Fact | As of | Source URL |
|---|---|---|
| DynamoDB global tables, eventual mode: replication about a second, last-writer-wins, transactions atomic only in origin region | Dec 2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/V2globaltables_HowItWorks.html |
| DynamoDB strong mode (GA Jun 2025): exactly three regions (one may be a witness), RPO zero; no TTL, LSIs or transactions; mode fixed at creation | Dec 2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/V2globaltables_HowItWorks.html |
| Aurora DSQL (GA May 2025): active-active strong SQL, designed for 99.99% single-region, 99.999% multi-region | May 2025 | https://aws.amazon.com/blogs/aws/amazon-aurora-dsql-is-now-generally-available |
| Aurora Global Database: lag typically under 1 s, promotion under 1 min (vendor figures) | Dec 2026 | https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html |
| ARC Region switch (Aug 2025, extended Feb 2026) orchestrates recovery but does not guarantee capacity | Feb 2026 | https://aws.amazon.com/about-aws/whats-new/2026/02/arc-region-switch-post-recovery-rdsblock |
| Kubernetes HPA defaults: 15 s interval, 10% tolerance, 300 s scale-down stabilization, none up; per 15 s, adds at most the larger of 100% or 4 pods | Dec 2026 | https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/ |
| OpenTelemetry: tracing, logs, baggage stable; metrics API and protocol stable, SDK "mixed" | Dec 2026 | https://opentelemetry.io/docs/specs/status/ |
| OpenTelemetry profiles: public Alpha, not for critical production; no GA found | Dec 2026 | https://opentelemetry.io/blog/2026/profiles-alpha/ |
| OpenTelemetry eBPF Instrumentation 1.0: Linux 5.8+ or RHEL 4.18 with backports | Dec 2026 | https://opentelemetry.io/docs/zero-code/obi/ |

## Sources

- https://sre.google/workbook/implementing-slos/
- https://sre.google/workbook/alerting-on-slos/
- https://sre.google/workbook/canarying-releases/
- https://sre.google/sre-book/embracing-risk/
- https://sre.google/sre-book/addressing-cascading-failures/
- https://sre.google/sre-book/monitoring-distributed-systems/
- https://sre.google/sre-book/managing-incidents/
- https://sre.google/sre-book/postmortem-culture/
- https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter
- https://aws.amazon.com/builders-library/using-load-shedding-to-avoid-overload
- https://aws.amazon.com/builders-library/workload-isolation-using-shuffle-sharding
- https://aws.amazon.com/builders-library/static-stability-using-availability-zones
- https://aws.amazon.com/builders-library/implementing-health-checks
- https://aws.amazon.com/builders-library/avoiding-fallback-in-distributed-systems
- https://aws.amazon.com/builders-library/minimizing-correlated-failures-in-distributed-systems
- https://aws.amazon.com/builders-library/automating-safe-hands-off-deployments
- https://docs.aws.amazon.com/whitepapers/latest/availability-and-beyond-improving-resilience/availability-with-redundancy.html
- https://docs.aws.amazon.com/wellarchitected/latest/reducing-scope-of-impact-with-cell-based-architecture/reducing-scope-of-impact-with-cell-based-architecture.html
- https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_testing_resiliency_failure_injection_resiliency.html
- https://research.google/pubs/the-tail-at-scale/
- https://blog.acolyer.org/2015/01/15/the-tail-at-scale/
- https://github.com/Netflix/concurrency-limits
- https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/adaptive_concurrency_filter
- https://brooker.co.za/blog/2021/05/24/metastable.html
- https://slack.engineering/slacks-migration-to-a-cellular-architecture/
- https://martinfowler.com/bliki/ParallelChange.html
- https://opentelemetry.io/docs/concepts/sampling/
- https://aws.amazon.com/message/101925/
- https://blog.cloudflare.com/18-november-2025-outage/
- https://blog.cloudflare.com/5-december-2025-outage/
- https://status.cloud.google.com/incidents/ow5i3PPK96RduMcb1SsW
- https://www.crowdstrike.com/en-us/blog/channel-file-291-rca-available/
- https://engineering.fb.com/2021/10/05/networking-traffic/outage-details/
- https://www.atlassian.com/blog/atlassian-engineering/post-incident-review-april-2022-outage
- https://about.roblox.com/newsroom/2022/01/roblox-return-to-service-10-28-10-31-2021
- https://github.blog/news-insights/company-news/github-availability-report-october-2026/
- https://www.infoq.com/news/2026/03/aws-multiaz-conflict-outage/
