# Interview preparation: study plans, mock interviews, question bank and resources

Last reviewed: December 2026.

Open this when someone wants to prepare for a system design or object-oriented design interview, asks for a study plan, practice question or resource, or wants a mock interview.

Builds on the primer's study guide, modernized. Labels such as (prep platform) mean practitioner advice, not company policy. Plans, budgets, tiers and rubric anchors are practice heuristics.

## Decision table

| Need | Default | Choose otherwise when |
|---|---|---|
| Study plan | Ask level, weeks left, target company type and weakest area, then use the plan grid | No answers: assume senior, 4 weeks, product company |
| Practice question | Tier 1, a pattern the user has not done | Target domain is known: pick from that category |
| Mock interview | Realistic mode: probe, no teaching until the end | User is new to the format: coach mode, pause after each phase |
| Delivery framework | The merged flow below | User already knows another framework: keep theirs, fill the gaps |
| Estimation | Only when the result changes the design | Interviewer asks for it explicitly |
| Further reading | One book or course, plus mocks | Deep gap: papers or a distributed systems course |

## Do I need to know everything?

No. Questions depend on level, background, role, company and luck. **Start broad, go deep in a few areas.** Learn patterns (fan-out, contention, aggregation), not memorized answers.

## How rounds work now

- Format is broadly stable: 45-60 minutes, open-ended, candidate-led. Probing is deeper and the bar is higher.
- Concepts once reserved for staff (geospatial indexing, stream delivery semantics, windowing) now reach senior rounds. Down-levelling is reported as common (Pragmatic Engineer, April 2025).
- Interviewers worried about AI cheating report changing questions: variants, multi-part problems, more "why" follow-ups (September 2025 survey, mostly about coding rounds).
- System design is standard from senior; some companies also use it for mid-level.

| Round type | What it covers | Delivery shape |
|---|---|---|
| Product design | System behind a product; more user flows and API detail | Merged flow below |
| Infrastructure design | Rate limiter, queue, cache | Merged flow; more internals and failure behavior |
| ML / GenAI system design | Framing, data, features, model, evaluation, serving, monitoring | Spend the middle on data, modelling and evaluation |
| Low-level / object-oriented design | Classes, code, extensibility, often concurrency | Requirements, entities, classes, code, extensibility (`ood.md`) |

- Meta calls its two variants "product architecture" and "system design"; prompts overlap.
- Behavioural overlap: Amazon is reported to mix Leadership Principle questions into technical rounds (prep platform). Prepare incidents, migrations and decisions you owned.
- **Tools:** physical whiteboard, Excalidraw-style canvas, a company tool, or only a shared document. Ask the recruiter and practice in that tool. Cost of skipping this: minutes lost fighting the canvas.
- **Round count and mix** vary by company and level and change often. Confirm with the recruiter.

### AI assistance during interviews

- The AI-enabled formats found are mainly **coding** rounds. No company policy permitting an AI assistant in a design round was found (as of December 2026).
- Default to **not allowed**. Ask the recruiter and follow the stated rule; hidden use can disqualify. See Volatile facts for named policies.

## Expectations by level

| Level | Bar | Strong signals | Common miss |
|---|---|---|---|
| Mid | Breadth over depth. Candidate leads requirements, API, schema, high level; interviewer drives deep dives. Must explain every component | Correct, working, explainable end to end; handles retries and duplicates | Boxes without understanding |
| Senior | Basics assumed. Deep in about two areas; finds the hard part and steers | Quantified targets, consistency choice defended, failures raised unprompted, degraded mode, observability, phased rollout | "Scalable" with no numbers; generic diagram |
| Staff | Deep in several areas; leads nearly the whole interview as a peer | Frames ambiguity, sets boundaries and non-goals, service vs platform, ownership and contracts, migration, cost, what not to build | Strategy without depth; adding boxes to look senior |
| Principal | No published company rubric found | Likely staff bar plus organization-level strategy, sometimes a review of past work (unverified) | Treating it as a bigger senior round |

No official company rubric is public. Prep sources converge on: navigating the problem, solution design, technical depth and trade-offs, production readiness, communication and ownership.

## Delivery framework

Merged from current prep frameworks. It refines the primer's four steps by adding API, entities, quantified non-functional requirements and an explicit deep-dive phase.

| Phase (primer step) | Do | 35 min | 45 min | 60 min |
|---|---|---|---|---|
| 1. Scope (step 1) | Users, about 3 functional requirements, 3-5 quantified non-functional ones, out of scope | 5 | 7 | 8 |
| 2. Entities, API, data model (step 3, pulled forward) | Nouns, operations, keys and access patterns | 4 | 5 | 7 |
| 3. High-level design (step 2) | Satisfy each API; trace one write and one read | 11 | 13 | 17 |
| 4. Deep dives (steps 3-4) | The 2-3 hardest problems, checked against the requirements | 12 | 16 | 22 |
| 5. Wrap-up | Trade-offs, what breaks at 10x, what to monitor, rollout | 3 | 4 | 6 |

The 35-minute column suits rounds where introductions eat into the slot (reported for Meta, prep platform).

**Non-functional checklist** (pick the few that drive the design):

- Consistency vs availability, per operation
- Latency target (p99 for which call), availability SLO
- Read:write ratio, bursts, data growth
- Durability, fault tolerance
- Security, compliance, privacy and retention
- Cost, operability, tenant fairness, client or environment constraints

**Estimate to decide.** Calculate when the number chooses between designs: one node or shards, cache or none, sync or async. State assumptions. Use `estimation.md`, and check whether one modern machine suffices before sharding.

**Deep-dive menu:** bottlenecks, contention, failures and retries, idempotency, consistency and ordering, hot keys, backpressure and overload, failure domains, observability, rollback, cost.

**Cost of any fixed framework:** it can sound recited and burn time on empty steps. Skip the data-flow or estimation step when it adds nothing, and follow interviewer cues immediately. Alternative frameworks cover the same ground:

| Framework | Steps |
|---|---|
| Hello Interview | requirements, entities, API, optional data flow, high level, deep dives |
| Alex Xu (ByteByteGo) | scope, high level with buy-in, deep dive, wrap-up |
| RESHADED (Educative) | requirements, estimation, storage, high level, API, detail, evaluation, distinctive feature |
| PEDALS | requirements, estimate, design, data model, components, scale |

Practice one and do not switch mid-interview.

**ML design budget** (prep platform, minutes): framing 5-7, high level 2-3, data 10, modelling 10, inference and evaluation 7, then deep dives.
**Low-level design budget** (prep platform, minutes): requirements 5, entities 3, class design 10-15, code 10, extensibility 5.

## Study plans

### Session loop

1. Learn one concept.
2. Answer one timed question aloud.
3. Compare with a reference solution.
4. Write down three gaps.
5. Redo the weakest part two days later, changing one requirement.

Cost: slow, and feels worse than reading. Reading solutions alone is faster but gives false confidence under probing.

### By timeline and level

| Time | Mid | Senior | Staff |
|---|---|---|---|
| **1 week** | Building blocks (2 days); one core question daily (URL shortener, rate limiter, feed, chat); 1 mock | Gap audit; contention and scaling patterns; payments, ride sharing, ad clicks; 2 mocks | Rehearse deep dives on own systems; 3 mocks on scoping and leading. Too little time for new ground |
| **2 weeks** | Concepts plus 10 questions; 2 mocks; add low-level design if in the loop | 12 questions across patterns; 3 mocks | 4-6 hard questions; own-project narratives; 4 mocks on migration, platform, cost |
| **4 weeks** | W1 fundamentals; W2-3 15 questions; W4 mocks and review | W1 gaps; W2 patterns; W3 hard topics (idempotency, hot keys, backpressure); W4 5+ mocks, plus low-level or ML if relevant | W1-2 own domain plus one adjacent; W3 reliability reading (Builders' Library, SRE overload chapters); W4 mocks |
| **8+ weeks** | Fundamentals with DDIA 2nd ed, then 25+ questions, weekly mocks; last 2 weeks company-specific | Add papers; build a small queue, cache or limiter; mock twice weekly | Add papers or distributed systems lectures; write two design docs; interview others; time-box |

- **AI-company add-on:** RAG, batch and streaming inference, GPU capacity, token rate limits, evaluation.
- **Always:** read the target company's engineering blog; questions often come from its domain.
- **Failure mode:** consuming material without speaking answers aloud. If time is short, cut reading, not mocks.

### Mapping onto this skill's files

| Study item | File |
|---|---|
| Building blocks and trade-offs | `concepts.md`, `data.md`, `messaging.md`, `networking-caching-apis.md`, `reliability.md` |
| Estimation | `estimation.md` |
| Worked solutions | `case-studies.md` |
| Object-oriented design | `ood.md` |

The primer's eight worked solutions (Pastebin/Bit.ly, Twitter feed and search, web crawler, Mint.com, social graph, search-query cache, sales rank, scaling on AWS) remain good practice for patterns. Mint, sales rank, social graph and query cache are now rare as prompts.

## Mock interview procedure (for the assistant)

### Setup

1. Ask in one message: target level, time available, round type, company type or domain, realistic or coach mode. Use defaults if unanswered.
2. Pick a question from the bank. Do not reveal tier or key idea. Prefer one the user has not studied; for repeats, change a requirement.
3. Privately prepare: scale assumptions (reuse `case-studies.md` where it applies), the 2-3 hard parts, one requirement twist, expected failure points.
4. State the rules: candidate leads; clarifying questions welcome; say "hint" if stuck.

### Run

| Phase | Interviewer behavior |
|---|---|
| Open | Give a one-line prompt and nothing more |
| Scope | Answer only what is asked, consistently. Vague question gets "What would you assume?" |
| API and high level | Let them drive. Ask them to trace one request. Interrupt only if a component is unexplained |
| Deep dive | Mid: you choose the topics. Senior: let them choose, then push. Staff: stay mostly silent, then challenge scope and ownership |
| Twist | One change: 10x or 100x traffic, multi-region, a failed dependency, stronger consistency, a hot tenant, a migration from a legacy system |
| Wrap-up | "What would you change, monitor, and roll out first?" |

Conduct rules:

- One question per turn. Stay in role; do not praise or correct mid-interview in realistic mode.
- You may not have a reliable clock. Ask the user to note elapsed time, or budget by phase and say when to move on.
- Hint ladder: nudge, then a narrower question, then the answer. Record each hint for scoring.
- Ask "why this, and what did you give up?" for major choices. Probe any named product until the reasoning or its limit shows.
- If asked "is this right?", answer as an interviewer would: "What worries you about it?"

### Score

Score each dimension 0-4: **0** absent, **1** major gaps, **2** adequate with prompting, **3** solid unprompted, **4** anticipates problems and leads.

| Dimension | Score 1 looks like | Score 3 looks like |
|---|---|---|
| Problem navigation | Designs before clarifying; too many requirements; stalls | Clear scope, quantified targets, finds the hard part, manages time |
| Solution design | No working end-to-end system; caches and queues before the core | Simple design satisfying every requirement; one request traced |
| Depth and trade-offs | Lists options without choosing; brand names as answers | Names alternative, chooses, states the cost; explains internals |
| Production readiness | Ignores crashes, retries, overload | Idempotency, degraded mode, alerts, rollout and rollback |
| Communication | Long silences; talks over interviewer; ignores cues | Structured, concise, checks direction, adapts to pushback |

**Level verdict:** judge who led and who found the weaknesses, not only the total. As a practice heuristic, any dimension below 2 blocks a "meets level" verdict. Say whether the performance read as below, at or above the target level, and that this is a practice estimate, not a company rubric.

### Report

1. Scores with one piece of evidence each, quoting the user's own choices.
2. Three strengths, three gaps.
3. The single highest-value fix, with a short model answer for that part only.
4. Next question, targeting the weakest dimension, and one thing to read.

**Limits of an AI mock:** it tends to be lenient, over-helpful and tolerant of vague answers, and cannot judge voice, pacing or whiteboard use well. Counter by demanding specifics; also do at least one mock with a person. A rehearsed monologue pasted in chat is not evidence of live ability: interrupt it.

## Probing questions

| Level | Probes |
|---|---|
| Mid | Worker dies mid-job: what happens? How do you avoid duplicate effects? Two users edit one record: who wins? Why a queue here? |
| Senior | Peak write rate, and what did it change? Which ordering do you actually need? How do you handle a hot key? What alert fires when users are hurt? How do you contain a slow consumer? |
| Staff | Should every team use this? Who owns the schema? How do you migrate three legacy systems without a big-bang rewrite? Where does standardizing hurt? What would you not build? |

| Topic | Probes |
|---|---|
| Storage | Why this store? What is the partition key? Which query becomes expensive? How do you reshard? |
| Caching | What is stale, for how long, and who notices? What happens on a cold cache or stampede? |
| Consistency | What does a user see right after writing? What if replicas disagree? |
| Messaging | Delivery guarantee? Poison message? Consumer lag grows for an hour: then what? |
| Failure | Dependency is slow, not down: timeouts, retries, shedding? Lose a zone or region? |
| Security | Where does the user identity come from? Who may read this object? How is abuse limited? |
| Operations | How do you deploy a schema change? How do you roll back? What does this cost most? |
| AI / LLM | How do you bound tokens per tenant? What can a semantic cache get wrong? How do you evaluate retrieval offline and online? Model provider fails? How do you stop an agent repeating a side effect? |

## Common failure modes

| Failure | Fix |
|---|---|
| Designing before clarifying | Spend the scope phase; write requirements down |
| No end-to-end system | Finish the simple path first, then optimize |
| Over-engineering (reads as junior) | Every component answers a named requirement; each adds failure modes and invites probing |
| Not quantifying, or math never used | Calculate only to decide, then state the decision |
| Non-functional requirements forgotten | Check each deep dive against them |
| Trade-offs listed, none chosen | "I pick X over Y because Z; the cost is W" |
| Name-dropping tools you cannot explain | Describe the property needed first, product second |
| Memorized design | Variants and repeated "why" expose it; practice with changed requirements |
| Over-documented schema | Keys, access patterns, important fields only |
| Trusting a user ID in the request body | Derive identity from the authenticated session or token |
| Skipping failure and operations | A key senior separator; raise them unprompted |
| Talking over the interviewer, long silences | Think aloud; pause for cues |

## Question bank

No real frequency data exists; rankings are prep-site aggregates. Tier 1 = core for any loop, 2 = common at senior, 3 = specialized. Tiers are judgment calls.

### Product

| Question | Tier | Key idea tested |
|---|---|---|
| URL shortener / Pastebin | 1 | ID generation, read-heavy caching, redirects |
| Chat / messenger | 1 | Persistent connections, per-conversation order, delivery state |
| News feed (Twitter, Facebook) | 1 | Fan-out on write vs read, celebrity skew |
| YouTube / Netflix | 1 | Upload, async transcoding, adaptive delivery, CDN |
| Typeahead | 1 | Per-prefix top-k, offline freshness |
| Dropbox / Drive | 1 | Chunking, dedup, versions, conflicts |
| Notification system | 1 | Fan-out, provider failure, idempotent send |
| Collaborative editor (Google Docs) | 2 | OT vs CRDT, presence, offline merge |
| Instagram | 2 | Feed plus media pipeline |
| Live comments | 2 | Real-time fan-out, SSE vs WebSocket |
| Post search | 2 | Inverted index, indexing lag |
| Tinder | 3 | Geo, idempotent match join |
| Video conferencing / online game | 3 | Real-time media or shared state |

### Location and marketplace

| Question | Tier | Key idea tested |
|---|---|---|
| Ride sharing (Uber) | 1 | Geo index, frequent location writes, matching |
| Proximity (Yelp, nearby friends) | 1 | Geohash or quadtree; static vs moving points |
| Food or local delivery | 2 | Three-sided dispatch |
| Maps | 3 | Tiles, routing, precompute vs freshness |

### Transactions and contention

| Question | Tier | Key idea tested |
|---|---|---|
| Ticket booking (Ticketmaster) | 1 | Inventory contention, expiring holds, waiting room |
| Payment system | 1 | Idempotency, state machine, reconciliation |
| Ledger / digital wallet | 2 | Double entry, integer money, cross-shard transfer |
| Hotel reservation | 2 | Availability search vs booking contention |
| Flash sale / auction | 2 | Hot inventory, fairness, ordering |
| Stock exchange | 3 | Matching engine, price-time priority, replay |

### Infrastructure and data

| Question | Tier | Key idea tested |
|---|---|---|
| Rate limiter | 1 | Bucket vs window, atomicity, fail open or closed |
| Web crawler | 1 | Politeness, dedup, frontier priority |
| Distributed cache | 1 | Consistent hashing, hot keys, stampedes |
| Key-value store | 2 | Quorums, CP vs AP, storage engine |
| Message queue | 2 | Partitions, offsets, redelivery, ordering |
| Job scheduler | 2 | At-least-once, safe claiming, dead letters |
| Metrics and alerting | 2 | Time series, downsampling, cardinality |
| Ad click aggregator | 2 | Late and duplicate events, reconciliation |
| Top-K | 2 | Windows, approximate counting, skew |
| Object store (S3-like) | 2 | Metadata separation, erasure coding |
| Leaderboard | 2 | Sorted sets, exact vs approximate rank |
| Code deployment | 2 | Canary, rollback, artifact fan-out |
| Code execution (LeetCode) | 2 | Sandbox isolation, queueing |
| Unique ID generator | 3 | Time-ordered IDs, clock skew |
| Distributed lock | 3 | Leases, fencing, consensus |
| Email service / CDN / single sign-on | 3 | Delivery, cache hierarchy, token validation |
| Webhook delivery | 3 | Retry, signing, ordering |
| Feature flags | 3 | Safe config rollout, staleness |

### AI and ML

| Question | Tier | Key idea tested |
|---|---|---|
| ChatGPT-style LLM serving | 2 | Streaming, continuous batching, KV cache, GPU fairness |
| RAG chatbot | 2 | Ingestion, hybrid retrieval, access control, evaluation |
| Recommendation system | 2 | Candidate generation and ranking, cold start |
| AI agent / support platform | 3 | Tool safety, durable workflows, human escalation |
| LLM gateway | 3 | Token limits, failover, cost attribution |
| ML serving and feature platform | 3 | Training/serving skew, drift |

### Low-level / object-oriented design

Parking lot, LRU/LFU cache with TTL, class-level rate limiter, elevator, vending machine, chess, logger, in-memory pub/sub, task scheduler, expense splitting. Graded on extensibility (new requirement mid-round) and concurrency, not just class names. `ood.md` covers the primer's older set (hash map, LRU cache, call center, deck of cards, parking lot, chat server).

## Resources

Free/paid as of December 2026. One active index plus one current question source covers most needs.

### Books

| Book | Cost | Use |
|---|---|---|
| *Designing Data-Intensive Applications*, 2nd ed (Kleppmann, Riccomini) | Paid | Foundations; adds cloud-native design, newer streaming and search |
| *System Design Interview* vols 1-2 (Xu) | Paid, some free previews | Interview walkthroughs; online course merges both. No vol 3 found (unverified) |
| *ML System Design Interview*; *Generative AI System Design Interview* (Aminian, Sheng, with Xu) | Paid | ML rounds; GenAI book is model-centric, thin on serving infrastructure and agents |
| *Fundamentals of Software Architecture*, 2nd ed | Paid | Staff-level architecture vocabulary |
| *Software Architecture: The Hard Parts* | Paid | Trade-off analysis, service granularity, distributed transactions |
| *Release It!*, 2nd ed (Nygard) | Paid | Stability patterns |
| Google SRE books | Free online | Load balancing, overload, cascading failure (SRE book ch. 19-22) |

### Courses, platforms, video

| Resource | Cost | Note |
|---|---|---|
| Hello Interview | Freemium | System, low-level, ML design; AI mocks |
| ByteByteGo | Paid courses; free video and newsletter | System design, OOD, ML, GenAI |
| Educative "Grokking Modern System Design" | Paid, some free | Includes AI and LLM cases; the older "Grokking the System Design Interview" is the legacy product |
| Jordan Has No Life (YouTube) | Free | Deep technical series |
| Gaurav Sen (YouTube) | Free; InterviewReady paid | Classic playlist is years old |
| Cambridge distributed systems (Kleppmann), 8 lectures | Free | 2021-22 page |
| MIT 6.5840 | Free | Paper-based; labs are heavy |
| AWS Builders' Library | Free | Retries and jitter, idempotency, load shedding, backlogs, rollback safety |

**Repos** (free): `donnemartin/system-design-primer` (maintained as a link collection; content is a 2017 snapshot), `ashishps1/awesome-system-design-resources`, `karanpratapsingh/system-design`, `ashishps1/awesome-low-level-design`, `madd86/awesome-system-design`, `sirupsen/napkin-math` (estimation numbers). Older but useful for reading: `binhnguyennus/awesome-scalability`, `ByteByteGoHq/system-design-101`.

### Papers (free, durable)

MapReduce, GFS, Bigtable, Dynamo, Raft, Spanner, ZooKeeper, Kafka, Memcache at Facebook, Zanzibar, DynamoDB (2022); older companions: Chubby (locks), Dapper (tracing). For LLM serving: Orca, vLLM/PagedAttention, Mooncake.

When reading papers or architecture write-ups, skip the nitty-gritty: note what problem each component solves, where it fails, and the lessons.

### Classics kept from the primer (links not re-checked)

| Topic | Reference |
|---|---|
| Web search | "The Anatomy of a Large-Scale Hypertextual Web Search Engine": infolab.stanford.edu/~backrub/google.html |
| Collaborative editing background | neil.fraser.name/writing/sync (then study OT and CRDT) |
| Exchange design | Jane Street talk: youtu.be/b1e4t2k2KJY |
| Rate limiting | Stripe blog post on rate limiters |
| ID generation | Twitter Snowflake announcement |
| Key-value internals | codecapsule.com "Implementing a key-value store" series |
| First pass on scaling | Harvard scalability lecture; "Scalability for Dummies"; "Scaling up to your first 10 million users" |

High Scalability is now best treated as an archive.

### Spaced repetition

The primer repo ships Anki decks under `resources/flash_cards/`: System Design (42 cards), System Design Exercises (8), OO Design (6). Offer to generate extra cards from `concepts.md` (question; definition, pros/cons, examples). Cost: cards build recall, not design judgment; pair with mocks.

## Changed since the 2017 primer

- Question mix moved to rate limiter, notifications, booking, payments, ad aggregation, metrics, scheduler, queue, object store, proximity, leaderboard and LLM serving.
- Short/medium/long tracks are now crossed with level.
- API, entities, quantified non-functional requirements and deep dives are explicit phases.
- Estimation is on demand rather than front-loaded.
- Operations matter: SLOs, observability, rollout, overload, failure domains, cost.
- AI topics and AI-use rules now exist.
- Dropped: stale resource and company-architecture link lists, garbage-collector prompt.
- Still valid: consistency, replication, sharding, caching, load balancing, queues, REST vs RPC.
- Primer topics marked under development (MapReduce, consistent hashing, scatter-gather): do not attribute detail on them to the primer.

## Interview one-liners

- "Let me confirm scope and the two or three targets that will drive the design."
- "I'll start with the simplest design that works, then stress it."
- "This number decides whether we need to shard, so let me estimate it."
- "I choose X over Y because of this requirement; the cost is Z."
- "Retries make this at-least-once, so the operation must be idempotent."
- "If this dependency is slow, we time out, shed or degrade like this."
- "The hard part here is contention on one key; I'll go deep there."
- "I would alert on user-visible latency and errors, and roll out in stages."
- "I haven't operated that product; here is the property I need from it."

## Volatile facts (verify before quoting)

| Fact | As of | Source |
|---|---|---|
| Meta: AI-enabled 60-minute coding round replaced one onsite coding round from about October 2025; other rounds AI-free; rollout scope unclear | Jul-Oct 2025 | https://www.404media.co/meta-is-going-to-let-job-candidates-use-ai-during-coding-tests/ |
| Canva: backend, ML and frontend candidates expected to use AI in an AI-assisted coding round | Jun 2025 | https://canva.dev/blog/engineering/yes-you-can-use-ai-in-our-interviews |
| Anthropic: no AI in live interviews unless told; take-homes without AI unless permitted | Jul 2025 | https://www.anthropic.com/candidate-ai-guidance |
| Datadog: AI only in announced AI coding interviews; not in other live technical rounds | May 2026 | https://careers.datadoghq.com/candidate-experience/interviewing-at-datadog-ai-guidelines/ |
| Google: press reports a pilot from H2 2026 allowing Gemini in a code-comprehension round, junior and mid-level, select US teams | May 2026 | https://finance.yahoo.com/sectors/technology/articles/asking-kid-math-test-without-151500986.html |
| Amazon: GenAI reportedly barred in interviews, with disqualification (unverified) | early 2025 | https://www.itpro.com/business/careers-and-training/amazon-bans-ai-tools-during-job-interviews |
| DDIA 2nd ed published (O'Reilly lists February 2026) | Mar 2026 | https://martin.kleppmann.com/2026/03/24/designing-data-intensive-applications-2e.html |
| Hello Interview: $58/month, $110/year, $368 lifetime, before VAT | Dec 2026 | https://www.hellointerview.com/pricing |
| Hello Interview lists 32 question breakdowns, 16 free | Dec 2026 | https://www.hellointerview.com/learn/system-design/answer-keys/intro |
| Educative Grokking Modern System Design: $59/month | Dec 2026 | https://www.educative.io/courses/grokking-the-system-design-interview |
| Primer repo: about 379,800 stars, not archived; latest `master` commits seen were March 2026 link fixes | Dec 2026 | https://github.com/donnemartin/system-design-primer |

## Sources

Rounds, levels, frameworks:

- https://newsletter.pragmaticengineer.com/p/the-reality-of-tech-interviews
- https://newsletter.pragmaticengineer.com/p/the-pulse-146
- https://www.hellointerview.com/learn/system-design/in-a-hurry/introduction
- https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery
- https://www.hellointerview.com/learn/system-design/in-a-hurry/how-to-prepare
- https://www.hellointerview.com/blog/the-system-design-interview-what-is-expected-at-each-level
- https://www.hellointerview.com/blog/meta-system-vs-product-design
- https://www.hellointerview.com/learn/ml-system-design/in-a-hurry/delivery
- https://www.hellointerview.com/learn/low-level-design/in-a-hurry/delivery
- https://hellointerview.substack.com/p/over-engineering-is-getting-you-down
- https://bytebytego.com/courses/system-design-interview/a-framework-for-system-design-interviews
- https://handbook-hld.pages.dev/curriculum/interview-framework/frameworks-compared/
- https://prachub.com/resources/system-design-interview-rubric-by-level-mid-level-vs-senior-vs-staff
- https://prachub.com/resources/top-30-system-design-questions-ranked-by-how-often-they-re-asked
- https://interviewing.io/guides/system-design-interview
- https://www.aced.io/courses/system-design-interviews/system-design-interview-prep

Learning:

- https://www.oreilly.com/library/view/designing-data-intensive-applications/9781098119058/
- https://www.oreilly.com/library/view/fundamentals-of-software/9781098175504/
- https://www.oreilly.com/library/view/software-architecture-the/9781492086888/
- https://pragprog.com/titles/mnee2/release-it-second-edition/
- https://sre.google/books/
- https://builder.aws.com/learn/topics/builders-library
- https://bytebytego.com/courses/genai-system-design-interview/introduction-and-overview
- https://pdos.csail.mit.edu/6.824/schedule.html
- https://www.cl.cam.ac.uk/teaching/2122/ConcDisSys/
- https://highscalability.com/
- https://www.youtube.com/@ByteByteGo
- https://www.youtube.com/@gkcs
- https://www.youtube.com/@jordanhasnolife5163

Papers:

- https://raft.github.io/raft.pdf
- https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf
- https://www.usenix.org/conference/atc22/presentation/elhemali
- https://www.usenix.org/conference/osdi22/presentation/yu
- https://arxiv.org/abs/2309.06180
- https://arxiv.org/abs/2407.00079
