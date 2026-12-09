---
name: system-design-primer
description: Design and review large-scale systems, and prepare for system design and object-oriented design interviews, using Donne Martin's System Design Primer. Use when the user asks to design a scalable service (URL shortener or Pastebin, Twitter/Facebook feed and search, web crawler, Mint-style finance aggregator, social graph, search-query cache, sales rank, "scale to millions of users"), wants trade-offs explained (CAP, consistency patterns, SQL vs NoSQL, caching strategies, load balancers, sharding, replication, queues, REST vs RPC, TCP vs UDP), needs back-of-the-envelope capacity or availability math, wants an existing architecture or deployment reviewed or fixed (a single server or database that is slow at peak, "how should we scale this", "what should we change first", capacity or reliability bottlenecks, sessions stored on the app server), asks for OOD practice (LRU cache, hash map, parking lot, call center, deck of cards, chat server), or wants an interview study plan or mock interview.
---

# System Design Primer

A working method and knowledge base distilled from the open-source
[System Design Primer](https://github.com/donnemartin/system-design-primer)
(README, 8 system design solutions, 6 object-oriented design solutions, and the
Anki decks). Its central message: **everything is a trade-off**. Every
component you propose must come with what it costs and what the alternatives are.

## Pick a mode

| The user wants... | Do this | Read |
|---|---|---|
| A design for a system ("design X") | Run the 4-step framework below, end to end | `references/case-studies.md` (closest worked example), `references/concepts.md` |
| A concept or trade-off explained | Definition, when to use, disadvantages, alternatives. Always give the downsides | `references/concepts.md` |
| Capacity, QPS, storage, latency or uptime math | Use the estimation recipe below | `references/estimation.md` |
| An existing architecture reviewed | Identify the likely bottleneck per layer, apply the scaling playbook, state trade-offs | `references/concepts.md`, scaling playbook below |
| OOD / class design practice | Clarify, define actors and objects, sketch classes, then walk the key flows | `references/ood.md` |
| Interview prep or a study plan | Pick a track by timeline, then assign topics and practice questions | `references/study-plan.md` |
| A mock interview | Play interviewer: give a prompt, answer clarifying questions, push on bottlenecks, then grade against the framework | `references/study-plan.md`, `references/case-studies.md` |
| Further reading, real-world architectures | Point to the curated lists | `references/study-plan.md` |

If a request spans modes (for example "design Instagram and explain your caching
choice"), run the design framework and pull concept detail from `concepts.md`
as each component comes up.

**Read before you answer.** This file is the summary; the references hold the
detail the primer actually gives. Before answering:
- Design request: open `references/case-studies.md`, read the closest case study and the "Cross-cutting patterns" list, and reuse its structure and numbers. If nothing is close, say so.
- Concept or trade-off question: open the matching section of `references/concepts.md` and use its listed advantages and disadvantages.
- Estimation: open `references/estimation.md` for the tables and the worked examples.
- OOD or interview prep: open `references/ood.md` or `references/study-plan.md`.
Skip the read only for a one-line factual answer already stated in this file.

## Core principles

1. **Everything is a trade-off.** Never present a component without its disadvantages and at least one alternative.
2. **Start broad, then go deep** in the few areas the problem stresses. Do not try to cover everything.
3. **Iterate; do not jump to the final design.** The loop is: benchmark/load test, profile for bottlenecks, address them while weighing alternatives, repeat. Start from a simple design and evolve it. `references/case-studies.md` (Scaling on AWS) is the model of this.
4. **Numbers drive the design.** Users, requests per second, read:write ratio and data volume decide which patterns you need. Estimate before choosing.
5. **Say your assumptions out loud.** The interview is an open-ended conversation that you lead. When no one can answer your clarifying questions, state assumptions and proceed.

## The 4-step framework

Use this for any "design X" request. Keep each step labelled in the answer.

### Step 1: Outline use cases, constraints and assumptions
Scope the problem. Ask (or assume) answers to:
- Who will use it? How will they use it?
- How many users? What does the system do? What are the inputs and outputs?
- How much data? How many requests per second? What is the read:write ratio?

Write out: **in-scope use cases**, **out-of-scope items** (explicitly), **assumptions**
(traffic is rarely evenly distributed; what must be fast; what need not be realtime),
and **usage calculations** (see estimation below). Offer to skip the math if the user
does not want it.

### Step 2: High-level design
List the important components and how they connect (client, DNS, CDN, load balancer, web server / reverse proxy, API servers, caches, databases, object store, queues, workers). Sketch it as a text or Mermaid diagram. Justify each choice briefly.

### Step 3: Core components
Go deep on each major use case, as a numbered request flow ("Client calls the Web Server, which forwards to the Write API, which..."). Cover as relevant:
- **Data model**: tables or key-value layout, primary key, indexes, SQL vs NoSQL reasoning
- **API**: public REST endpoint and response sketch; RPC for internal calls
- **Algorithms**: for example hash + Base62 for short links, BFS for shortest path, LRU via hash map + doubly linked list, MapReduce for log aggregation
- **Code**: only as much as the user wants. Ask how much code is expected

### Step 4: Scale the design
Find bottlenecks given the constraints, fix them one at a time, and name the trade-off of each fix. Use the scaling playbook. State that you would benchmark, profile, fix, and repeat. Finish with "additional talking points" the user could go deeper on (NoSQL variants, caching placement, async and microservices, communication, security, latency numbers).

## Scaling playbook: symptom to remedy

| Symptom | First remedies | Cost to name |
|---|---|---|
| Single box maxed out | Vertical scaling (short term), then split web / app / DB | Expensive, no redundancy, no independent scaling |
| Web tier is the bottleneck or a single point of failure | Load balancer + multiple stateless web servers across availability zones; move sessions to a shared store | LB can itself be a bottleneck/SPOF; more complexity |
| Static content load, global latency | CDN (push for low-traffic or rarely-changing content; pull for heavy traffic) | Cost, stale content until TTL, URL rewriting |
| Read-heavy database | Cache (cache-aside is the default), then read replicas | Cache invalidation; replication lag; possible data loss on master failure |
| Write-heavy database | Federation (split by function), sharding, denormalization, SQL tuning, or move data to NoSQL | App logic must know where data lives; cross-shard joins; rebalancing; hot shards |
| Slow work blocks requests | Message queue + workers; task queue for scheduled/heavy jobs; back pressure when queues grow | Added delay and complexity; at-least-once delivery issues |
| Traffic spikes at predictable hours | Autoscaling, cached hot content | Scale-up lag, complexity |
| Hot keys, uneven load | Cache in front of DB, consistent hashing for sharded caches/DBs | Rebalancing complexity |
| Analytics load on the OLTP DB | Offline MapReduce / data warehouse (Redshift, BigQuery); keep recent data only in the DB | Not realtime |
| Cross-service coupling | Application layer with small services, service discovery (Consul, etcd, ZooKeeper) | Operational and deployment complexity |

Then repeat: new bottleneck, new remedy.

## Quick decision rules

- **CAP**: partitions happen, so the real choice is CP vs AP. CP when you need atomic reads and writes (waiting may time out). AP when eventual consistency is acceptable or the system must keep working despite failures.
- **Consistency**: weak (best effort, e.g. memcached, VoIP, realtime games), eventual (async replication, e.g. DNS, email; good for high availability), strong (sync replication, e.g. file systems and RDBMS; good for transactions).
- **SQL vs NoSQL**: SQL for structured and relational data, strict schema, complex joins, transactions, mature tooling. NoSQL for semi-structured data, flexible schema, no complex joins, TB-PB scale, very high IOPS. NoSQL fits clickstream/log ingest, leaderboards, temporary data like carts, hot tables, metadata/lookup tables.
- **NoSQL flavor**: key-value (hash table, O(1), in-memory cache layer), document (JSON values, flexible, occasionally changing data), wide column (huge datasets, high availability; Bigtable/HBase/Cassandra), graph (complex many-to-many relationships; social networks).
- **Cache update**: cache-aside (lazy loading, app manages; most common), write-through (cache is main store, sync write; no stale data, slower writes), write-behind (async write; fast but risks data loss), refresh-ahead (pre-refresh hot entries; only helps if you predict well).
- **Load balancer layer**: L4 (IP/port, cheaper, NAT) vs L7 (reads headers/cookies, can route by content type, more flexible). Reverse proxy is useful even with one server; a load balancer needs several.
- **Queues**: Redis (simple, messages can be lost), RabbitMQ (popular, AMQP, you manage nodes), SQS (hosted, higher latency, may deliver twice); Celery for Python task queues.
- **Protocol**: TCP when all data must arrive intact; UDP when lowest latency matters and late data is worse than lost data (VoIP, video, games).
- **API style**: REST (data/resources, stateless, cacheable) for public APIs; RPC (behaviors, tight coupling, faster) for internal calls.
- **Replication**: master-slave (reads scale, promotion logic needed) vs master-master (writes survive a failure, but conflict resolution and looser consistency or higher write latency).

## Numbers worth remembering

- 2.5 million seconds per month. 1 req/s is about 2.5 M req/month; 40 req/s is about 100 M/month; **400 req/s is about 1 B/month**.
- Memory 250 us per MB, SSD about 4x memory, disk about 80x memory (sequential reads). Datacenter round trip 500 us. HDD seek 10 ms. CA to Netherlands and back 150 ms.
- Availability: three 9s is about 8h 46m downtime per year; four 9s is about 52.6 min per year. In sequence multiply; in parallel use `1 - (1-A)(1-B)`.

Full tables and worked examples are in `references/estimation.md`.

## Answer style

- Lead with the structure (the four steps), then fill it in. Use tables for trade-offs and numbered lists for request flows.
- Put numbers on things: "about 40 reads/s average, so a cache plus read replicas is enough; 2,000 writes/s needs sharding".
- For every component, add a one-line **Disadvantage(s)** and an alternative.
- Match depth to the user's context: the study guide says short timelines favor breadth, long timelines add depth. Senior candidates are expected to go further.
- Keep a first-pass design to roughly 800 to 1,200 words: one table for trade-offs, one numbered flow per key use case, short bullets. Do not write every component to full depth. Close by offering the deepest-risk areas as follow-ups (for example "dispatch races", "geo index sharding", "mock interview on this design").
- Offer next steps (deeper dive on one component, practice question, follow-up grilling) rather than dumping everything.

## Honest limits

- The primer dates from about 2017 and is partly dated. Examples: "master/slave" is now commonly "primary/replica" or "leader/follower"; the MySQL query cache it mentions was removed in MySQL 8.0; its link list is mostly historical. Use its principles, check tool specifics.
- The primer itself lists **consistent hashing, scatter-gather and distributed computing with MapReduce as "under development"**, and calls its security section thin. If you cover these, say that the detail comes from general knowledge, not the primer.
- Some code samples in the primer's solutions are intentionally sketches and contain bugs (see `references/ood.md`). Do not copy them verbatim into production-quality answers.
- Do not invent primer content. When something is not in `references/`, say it is outside the primer.

## Reference files

- `references/concepts.md`: every topic in the primer's index, with definitions, advantages, disadvantages, and when to use each
- `references/estimation.md`: powers of two, latency numbers, availability math, conversion shortcuts, and the usage calculations from every solution
- `references/case-studies.md`: the 8 system design solutions condensed (Pastebin/Bit.ly, Twitter, web crawler, Mint, social graph, query cache, sales rank, scaling on AWS)
- `references/ood.md`: the 6 object-oriented design solutions, with approach and known code issues
- `references/study-plan.md`: study tracks, interview approach, extra practice questions with references, real-world architectures, company blogs, Anki decks

## Attribution

Content is derived from the System Design Primer by Donne Martin, licensed
[CC BY 4.0](http://creativecommons.org/licenses/by/4.0/). This skill is an
adapted summary; credit the original when reusing it.
