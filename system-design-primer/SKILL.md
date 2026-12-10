---
name: system-design-primer
description: Design and review large-scale software and AI systems, and prepare for system design and object-oriented design interviews. Use when the user asks to design a scalable service (URL shortener, feed, chat, video, ride matching, ticketing, payments, RAG or LLM serving, agents, recommendations), wants trade-offs explained (CAP/PACELC, consistency, SQL vs NoSQL, sharding, replication, caching, load balancing, queues vs logs, REST vs gRPC, monolith vs microservices), needs capacity, latency, cost or availability estimates, wants an existing architecture reviewed or fixed (a server or database slow at peak, "how should we scale this", "what should we change first", reliability, security or cost problems, sessions stored on the app server), asks for OOD or low-level design practice (LRU cache, parking lot, elevator, rate limiter), or wants an interview study plan or mock interview. Based on the System Design Primer, updated December 2026.
---

# System design

A working method and knowledge base. It started from the open-source
[System Design Primer](https://github.com/donnemartin/system-design-primer) (2017) and was
modernized in December 2026 with current practice. Its central message still holds:
**everything is a trade-off**.

## Pick a mode and read first

| The user wants... | Do this | Read |
|---|---|---|
| A design ("design X") | Run the method below | `references/case-studies.md`, plus the topic file for the hardest part |
| An AI or ML system (LLM app, RAG, agents, recommendations) | Same method, add token, GPU, quality and safety budgets | `references/ai-systems.md` |
| A review of an existing system | Find the measured bottleneck or risk, fix in order of payoff | Playbook below, plus the matching topic file |
| A concept or trade-off explained | Definition, when to use, disadvantages, alternative | The matching topic file |
| Capacity, latency, cost or uptime math | Show assumptions and units | `references/estimation.md` |
| OOD / low-level design | Clarify, model, code, test | `references/ood.md` |
| Study plan or mock interview | Follow the procedure there | `references/study-plan.md` |
| Real-company evidence | Quote the entry with its year | `references/real-world.md` |

**Topic files** (open the one or two that matter, not all):

| File | Covers |
|---|---|
| `references/concepts.md` | Core fundamentals; start here for basic questions |
| `references/data.md` | Datastores, consistency, replication, sharding, search, vectors, analytics, backup |
| `references/messaging.md` | Queues, logs, pub/sub, idempotency, outbox, sagas, workflows, streaming, live updates |
| `references/networking-caching-apis.md` | Caches, CDN, edge, DNS, load balancing, protocols, API design, rate limiting |
| `references/reliability.md` | SLOs, overload, retries, cells, multi-region, deploys, observability, outages |
| `references/architecture.md` | Monolith vs services, compute choices, staged scaling, tenancy, cost |
| `references/security.md` | Threat modeling, identity, authorization, encryption, privacy, abuse, LLM security |
| `references/building-blocks.md` | Hashing, consensus, locks, IDs, CRDTs, probabilistic structures, tail latency |
| `references/freshness.md` | Which facts expire and how to verify them |

Read before answering. Skip it only for a one-line fact already stated in this file.

## Core principles

1. **Everything is a trade-off.** Every component gets its cost and an alternative.
2. **Start with the simplest design that meets the requirements**, then add parts for a stated requirement or measured bottleneck. One well-run database, a modular monolith and managed services go a long way.
3. **Numbers drive the design.** Estimate when the result changes a choice.
4. **Design for failure and overload**, not only for the happy path.
5. **Security, privacy, operability and cost are requirements**, not afterthoughts.
6. **Principles outlast products.** Lead with the technique; name a product as an example.
7. **State assumptions.** If nobody can answer your questions, say what you assume and proceed.

## The method for "design X"

The primer's four steps (use cases, high-level design, core components, scale), refined. Keep the phases visible in the answer.

1. **Scope.** About three functional requirements and three to five quantified non-functional ones (latency percentile, availability SLO, consistency per operation, durability, security, cost). Say what is out of scope.
2. **Estimate** requests per second (average and peak), storage, bandwidth, and for AI systems tokens and GPUs. Check whether one machine or one database suffices.
3. **API, entities and data model.** Operations, keys, access patterns, then the datastore.
4. **High-level design.** A text or Mermaid diagram. Trace one write and one read.
5. **Deep dives** on the two or three hardest problems: contention, hot keys, consistency, idempotency, fan-out, overload.
6. **Harden and operate.** Failure of each dependency, blast radius, security and abuse, what to monitor, rollout and rollback, main cost driver.
7. **Wrap up** with the trade-offs made and what breaks at 10x.

## Review and scaling playbook

Measure first. For a review, order changes by user impact against effort, and say what evidence would confirm each diagnosis.

| Symptom | First remedies | Cost to name |
|---|---|---|
| Unknown cause | Metrics, traces, slow-query log, load test | Time before any fix |
| One box maxed out | Bigger instance; split web, app and database | Ceiling and single point of failure remain |
| App tier is the bottleneck or fragile | Stateless instances across zones behind a load balancer; sessions in a shared store | More parts; shared store must be reliable |
| Read-heavy database | Indexes and query fixes, connection pooling, cache-aside, read replicas | Invalidation, replica lag |
| Write-heavy database | Tune and scale the primary, batch, move append-heavy or derived data out, split by function, then shard or distributed SQL | Cross-shard queries, migration, hot shards |
| Cache stampede or hot key | Request coalescing, jittered TTL, stale-while-revalidate, local cache | Staleness |
| Static or global traffic | CDN with versioned URLs | Purge and staleness |
| Slow work blocks requests | Queue plus idempotent workers, or a durable workflow | Delay, duplicates, dead letters |
| Dual writes drift (database and queue) | Transactional outbox or change data capture | Pipeline to operate; consumers dedupe |
| Dependency failures cascade | Deadlines, one layer of jittered retries with a budget, shed load, degrade gracefully | Some requests are refused |
| One tenant or bad deploy takes everyone down | Per-tenant limits, canaries, cells | Operational overhead |
| Analytics hurts production | CDC into a warehouse, lakehouse or columnar store | Freshness lag |
| Bill growing fast | Cost per request, right-size, cache, storage tiers, check egress | Engineering time |

## Quick decision rules

- **CAP/PACELC:** partitions happen; during one, choose per operation between refusing and serving stale. Otherwise the choice is latency against consistency.
- **Datastore:** relational (PostgreSQL or MySQL) by default. Choose key-value or wide-column for known access patterns at very large scale, distributed SQL for cross-region or beyond-one-writer transactions, object storage for blobs, a search index or vector index only when queries need it.
- **Cache:** cache-aside with a TTL by default; know how entries are invalidated and what happens when the cache is empty.
- **Async:** a queue distributes work; a log keeps events for replay and many consumers. Delivery is at-least-once in practice, so make effects idempotent.
- **Transactions:** keep them in one database or shard; across services use a saga with compensations rather than two-phase commit.
- **API:** REST for public APIs, gRPC for internal calls, GraphQL when clients need varied shapes; paginate with cursors; accept idempotency keys on unsafe retries.
- **Architecture:** modular monolith first; split a service for a named reason (scale, team ownership, release cadence, isolation).
- **Region strategy:** multiple zones by default. Multiple regions only with a stated RTO, RPO and consistency choice.
- **AI:** start with a hosted model; add retrieval for private or changing knowledge; use a plain workflow before an agent; treat model output and retrieved text as untrusted.

## Numbers worth remembering

Orders of magnitude for planning; conditions and sources are in `references/estimation.md`.

- 86,400 seconds per day (about 10^5); about 2.5 million per month. 400 requests/s is about 1 billion/month.
- Memory access about 100 ns; local NVMe read tens of microseconds; network SSD about 0.5 ms or more.
- Round trip: same zone under 1 ms, cross-zone about 0.5-1.3 ms, across a continent 60-75 ms, between far continents 150-260 ms.
- Availability: 99.9% is about 8.8 hours of downtime a year; 99.99% about 52.6 minutes. Serial dependencies multiply. Redundancy helps only as far as failures are independent.
- Little's law: concurrency = arrival rate x time in system. Latency climbs sharply as utilization nears 100%.

## Answer style

- Lead with the recommendation or structure, then the detail. Tables for trade-offs, numbered lists for request flows.
- Put numbers on claims and label estimates as estimates.
- Keep a first-pass design to roughly 900 to 1,400 words. Offer the riskiest areas as follow-ups instead of expanding everything.
- Match depth to the user: more breadth for short preparation, more operational depth for senior levels.
- In a mock interview, play the interviewer and do not teach until the end.

## Freshness and honesty

- Reference files were last reviewed in **December 2026**. Versions, prices, limits, product status, standards and model names expire. When one matters and you have web access, verify it; otherwise quote it with its date. See `references/freshness.md`.
- "(unverified)" in a reference file means the claim rests on a secondary source or background knowledge. Do not present it as established.
- Do not attribute modern material to the primer. Say it comes from this skill's later research.
- Never invent a number, source or company practice.

## Attribution

Derived from the System Design Primer by Donne Martin, licensed
[CC BY 4.0](http://creativecommons.org/licenses/by/4.0/), then substantially rewritten and
extended. Credit the original when reusing it.
