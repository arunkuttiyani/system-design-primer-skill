# Asynchronous and event-driven design

Last reviewed: December 2026.

Open this when a design involves queues, event logs, background jobs, cross-service consistency, stream processing, feed fan-out or live updates to clients.

## Which async primitive when

| Need | Default | Choose otherwise when / watch out |
|---|---|---|
| Caller needs the result now | Synchronous call | Work is slow or downstream is flaky: accept, queue, expose status |
| Background work items | Managed queue (SQS, Cloudflare Queues, RabbitMQ quorum queue) | Must commit atomically with data: database queue. Watch duplicates and DLQ |
| One event, independent subscribers | Pub/sub with a queue per subscriber (SNS+SQS, Pub/Sub, EventBridge) | Replay or per-key order: log. Watch ordering limits and quotas |
| Replay, many consumer groups, per-key order | Partitioned log (Kafka-compatible, Kinesis) | Independent slow records: share groups, which give up key order. Watch hot keys |
| Database change must emit an event | Outbox plus CDC or polling | Queue in the same database: enqueue in the same transaction |
| Multi-service transaction | Saga | Data can live in one database: local transaction |
| Multi-step, timers, approvals | Durable workflow engine | One restartable step: plain queue |
| History and audit | CRUD plus outbox events and an audit table | History is the domain (ledger): scoped event sourcing |
| Joins, windows, stateful aggregates | Stream processor | Hours of staleness are fine: batch |
| Long delay or cron | Managed scheduler or workflow timer | Firing is at-least-once |
| Live client updates | SSE; push when offline | Two-way and frequent: WebSocket |

Ask in order: Is the result needed now? One job or a process? Is replay needed? What must stay ordered? What happens on a duplicate? What if consumers are down for an hour? How do database and event stay consistent? How fresh must results be?

## Queue vs log vs pub/sub

| Model | Mechanics | Use for | Costs and failure modes |
|---|---|---|---|
| Queue | Competing consumers; per-message ack and retry; removed on success | Independent work items | Weak or no ordering; no replay; duplicates |
| Log | Retained, partitioned; consumers track offsets; order per partition | Events, CDC, audit, rebuilding projections | Partition count caps group parallelism; one bad record can block a partition |
| Pub/sub | Each subscription gets its own copy, buffer, retries and DLQ | Producers should not know consumers | Cost grows with subscribers; every contract change affects unknown readers |

Products now overlap: logs offer queue semantics and queue brokers offer streams. Choose by semantics, not brand.

### Partitioned log essentials (Kafka as the example)

- Records with the same key go to the same partition. In a classic consumer group each partition has one consumer, so extra consumers sit idle.
- Size partitions from measurement: at least max(target / per-partition producer throughput, target / per-partition consumer throughput). Leave one to two years of headroom, because changing the count remaps keys.
- Too many partitions cost file handles, election time, latency and client memory.
- Time or size retention gives a replay window. **Compaction** keeps at least the latest value per key, for changelog and state topics. Delete markers (tombstones) expire, so a badly lagged consumer can miss deletes.
- **Tiered storage** moves closed segments to object storage, giving long retention and faster broker recovery. Costs: no compacted topics, a storage plugin to supply, slower catch-up reads.
- **Share groups** add queue semantics to a topic: consumers can outnumber partitions, records are locked, then accepted, released or rejected, with capped delivery attempts. At-least-once, no order across batches, and retention can delete unprocessed records. Use for slow, independent per-record work; keep consumer groups when key order matters.
- **Object-storage-native designs** cut cross-zone replication traffic at the price of higher latency.

### Brokers and services

| Option | Fits | Watch out |
|---|---|---|
| Amazon SQS | Hosted work queue; FIFO variant orders per message group | FIFO dedup window is short; quotas |
| SNS to SQS, Google Pub/Sub, EventBridge | Durable fan-out; EventBridge adds content-based routing | Ordering limits; quotas |
| Kafka-compatible logs (Kafka, Redpanda), Kinesis | Replay, many consumers, per-key order | Hot keys, partition or shard planning, cost |
| Pulsar | Multi-tenancy, queue plus stream | More components, smaller ecosystem |
| RabbitMQ (quorum queues, streams) | Rich routing, task queues | Quorum queues suit huge backlogs or large fan-out poorly; streams lack TTL, priorities and dead-letter exchanges |
| NATS JetStream | Light, low-latency service and edge messaging | Check sync policy (below) |
| Redis Streams | Modest scale, Redis already present | Durability follows persistence settings |
| Postgres queue (for example pgmq) | Small systems, transactional enqueue | Database load and bloat |

**Verify durability claims.** An acknowledgement does not always mean the data reached disk. A 2025 Jepsen test of NATS JetStream 2.12.1 found acknowledged writes lost, with fsync running only every two minutes by default. RabbitMQ streams do not explicitly fsync either. Check fsync and replication settings, and failure-test reports, before promising no data loss.

## Delivery semantics and idempotency

| Semantics | How | Cost |
|---|---|---|
| At-most-once | Commit before processing, or never retry | Loses messages; fine for lossy telemetry |
| At-least-once (normal default) | Ack after processing | Duplicates |
| Effectively-once | At-least-once plus idempotent processing, or one atomic transaction inside a single system | Extra state and writes |

Never promise network-level exactly-once. Make the effect happen once.

- **Natural idempotency** (cheapest): upsert, set a state instead of incrementing, conditional update on a version number. Cost: not every operation can be phrased this way.
- **API idempotency key:** the client creates one key per logical operation and reuses it on every retry; the server stores the key with the result and replays it. Cost: a key store, an expiry policy, and handling of concurrent requests with the same key (use a unique constraint).
- **Idempotent consumer (inbox):** insert (subscriber ID, message ID) into a processed-messages table in the **same transaction** as the business change; a unique violation means skip. Cost: a write per message and cleanup of old IDs. A separate cache check without that transaction leaves a crash window.
- **Broker deduplication** has a bounded window (SQS FIFO: minutes) and cannot catch a business event the application sends again. Keep business keys.
- **Visibility-timeout trap:** if processing outlasts the lock, another worker gets the same message while the first is still running. Set the timeout above tail latency and heartbeat long work.

### Kafka's exactly-once boundary

The idempotent producer drops retried batches using per-partition sequence numbers. Transactions write atomically across partitions together with consumer offsets, and consumers read committed data only. This covers read-process-write **inside Kafka**.

It does not cover HTTP calls, emails, payments, ordinary database writes, an application re-publishing the same event, or non-deterministic logic. External sinks need idempotent writes or transaction coordination. Cost: longer commit intervals raise throughput but delay visibility.

## Outbox, CDC and inbox

**The dual-write problem:** "update the database, then publish" can lose the event; "publish, then update" can announce something that never happened. A database write plus a publish is not atomic by itself.

**Transactional outbox:** write the business rows and an event row in one local transaction; a relay publishes the event row. Include an event ID for dedup, the aggregate type, the aggregate ID (use as message key to keep per-entity order), the event type and a payload. Treat the payload as a public contract, not a dump of the internal model.

| Relay | Cost |
|---|---|
| Polling publisher | Simple; adds query load and polling delay |
| Change data capture (CDC) log tailing, for example Debezium | Connector to operate; coupled to the database's replication machinery |

- Delivery is still at-least-once, so consumers need the inbox or natural idempotency.
- **Postgres failure mode:** a replication slot retains WAL until the consumer confirms, so a stalled connector can fill the disk. Use heartbeats and alert on slot lag. `max_slot_wal_keep_size` protects the disk by sacrificing the slot, after which the connector must be recovered.
- CDC on raw tables skips the outbox but exposes your schema as the contract.
- **Alternative:** a queue table in the same database needs no relay. Workers claim rows with `FOR UPDATE SKIP LOCKED`; add a lease timeout to recover jobs from crashed workers; watch write and vacuum load.

## Sagas vs two-phase commit

**2PC/XA across services** is usually the wrong choice: every participant must support it, locks are held across network calls, and a failed participant or coordinator can stall the others. It is still normal inside distributed databases.

**Saga:** a chain of local transactions, each with a compensating action for rollback.

- Compensations are new business actions (refund, release stock), not rollbacks. They must be idempotent and retryable.
- Put irreversible steps (send email, ship) as late as possible.
- **No isolation:** others can see intermediate state. Counter with PENDING states (semantic locks), reserve-then-confirm, commutative updates and version checks.

| Style | Good for | Cost |
|---|---|---|
| Choreography (services react to events) | Two or three steps | Flow becomes hard to trace as it grows |
| Orchestration (explicit coordinator) | Branching, timeouts, visibility | One more component; can accumulate business logic |

## Durable workflow engines

The engine journals each step. After a crash it replays the journal, skips completed steps and resumes. Durable timers and external signals handle waits for humans or deadlines. Examples: Temporal, AWS Step Functions, Restate, DBOS, Cloudflare Workflows, Lambda durable functions.

**Queue or engine?** Use a queue when the work is one self-contained job that can restart from the top. Use an engine when it is "do A and then B", waits on a person or timer, or must not repeat costly side effects.

Rules:
- Keep orchestration code deterministic, since replay re-executes it. Put I/O, clocks and randomness inside recorded steps.
- Make every step idempotent: a crash after the side effect but before the journal write re-runs it.
- Version workflows that are still running when you deploy.
- Pass references, not large payloads.

Costs: platform dependency, history and payload limits, per-step pricing.

## Event sourcing and CQRS

**Event sourcing:** each entity's event stream is the system of record; current state comes from replaying events, with snapshots to shorten replay. Helps audit, temporal queries, ledgers and building new read models.

Costs and failure modes:
- Event schemas live forever: version them, use tolerant readers or upcasters.
- Reads are eventually consistent and ad hoc queries need projections.
- Erasure laws: keep personal data outside events, or encrypt per subject and destroy the key.
- Expensive to adopt and to back out.
- A Kafka topic is not an event store: no efficient per-entity read and no optimistic concurrency check.

**CQRS:** separate write and read models. It helps in specific bounded contexts where read and write shapes or scale differ sharply. Costs: two models, synchronization and stale reads. Often a reporting database or read replica is enough.

**Default:** CRUD, plus outbox events, plus read projections where needed. Publishing events is not event sourcing.

## Stream processing

Use a stream processor for joins, windows and stateful aggregates. Per-record transforms need only a consumer; moving data needs only a connector.

- **Event time vs processing time:** compute on when the event happened if results must be correct under delay and replay.
- **Watermark:** a statement that no more events at or before time t are expected. Later arrivals are dropped, sent to a side output or used to update results. A slower watermark buys completeness with latency and state.
- Operators with several inputs advance at the minimum watermark, so one idle partition can stall output.
- **Windows:** tumbling (fixed, disjoint), sliding (overlapping), session (gap-based).
- **Exactly-once pipeline:** replayable source, checkpointed state, and a transactional or idempotent sink. A transactional sink commits when a checkpoint completes, so output latency follows the checkpoint interval.

| Engine | Fits | Cost |
|---|---|---|
| Flink | Large state, event time, many sources, SQL | A cluster and state to operate |
| Kafka Streams | Library in your service; Kafka in and out | Tied to Kafka |
| Spark Structured Streaming | Lakehouse-centric micro-batch | Higher latency in micro-batch mode |

### Batch vs stream, lambda vs kappa

- Start from freshness: hours, use batch; minutes, incremental or micro-batch; seconds or less, streaming.
- **Lambda** (batch plus speed layer, merged at read) forces two implementations of the same logic that are hard to keep consistent.
- **Kappa** (one streaming job; reprocess by replaying the log into a new table, then switch) avoids that, but needs long retention and temporary duplicate capacity.

## Backpressure, retries, dead letters and lag

A queue turns a spike into latency. It does not turn sustained overload into capacity.

- **Backpressure** slows producers: bounded buffers, pull consumption, throttles (429/503 with retry guidance).
- **Load shedding** rejects work early to protect useful throughput. Use shedding or durable buffering for callers you cannot slow. Cost: some requests fail by design.
- Bound queues by size **and age**; propagate deadlines and drop abandoned work. Under overload consider serving newest first, at the cost of starving old items.
- **Retries:** transient errors only, exponential backoff with jitter, a retry budget, and at only one layer. Retries stacked across layers multiply load exponentially.
- **Backlog math:** drain time = backlog / (consume rate - arrival rate). Recovery can need about double normal capacity for roughly the length of the outage.
- **Concurrency cap:** in-flight work = arrival rate x latency. Slow dependencies inflate it.
- Isolate noisy tenants with separate queues, shuffle sharding or fair queuing.

**Dead-letter queue (DLQ) and poison messages**
- Bound delivery attempts, then park the record. In a Kafka consumer group a poison record otherwise blocks its partition.
- Retry-topic pattern: republish a failed record to a delayed retry topic and commit the original so the partition keeps moving; after the last tier, send to the DLQ. Cost: **ordering breaks** and idempotency becomes mandatory.
- A DLQ needs an alarm, an owner, and list, replay and purge tooling. Otherwise it is slow data loss.

**Consumer lag:** alert on the age of the oldest unprocessed message, not only offset count. Usual causes: slow downstream, key skew, poison record, rebalance churn, too few consumers or partitions.

## Partition keys, ordering and hot keys

- Order exists per partition, shard, ordering key or message group, not cheaply across the system.
- Key on the smallest entity whose events must stay ordered (order ID, account ID).
- **Hot key:** one celebrity or tenant saturates a partition while others idle; more consumers do not help. Options: salt or sub-key where order permits (readers must merge), isolate large tenants (more operations), pre-aggregate (loses detail), or give up ordering.
- Retry topics, DLQ replay, standard queues and share groups can all reorder. Defend with a per-entity version: ignore stale updates, and hold or refetch on gaps.
- With Kafka's idempotent producer, order survives retries with up to 5 in-flight requests; without it, use 1 if order matters.

## Fan-out for feeds

| Strategy | Mechanics | Cost |
|---|---|---|
| Push (on write) | Write each post ID into followers' precomputed timelines | Heavy writes for popular authors; storage for inactive users |
| Pull (on read) | Merge followees' posts at request time | Expensive, slower reads |
| Hybrid (usual answer) | Push for most; pull and merge very-high-follower authors | Two code paths and a threshold to tune |

- Skip inactive users and rebuild their timelines on read; cap timeline length; store IDs, not post bodies.
- Derive the celebrity threshold from write cost; it is not a constant.
- Isolate large fan-out jobs so one post cannot delay everyone's feed.

## Scheduling and delayed jobs

- Options: queue delay for short waits, a managed scheduler, a workflow timer, or a database table with `run_at` polled by workers (adds database load).
- Queue delays have ceilings (SQS: minutes). Kafka has no native per-message delay (unverified), so use tiered retry topics or an external scheduler.
- **Celery on Redis trap:** unacked tasks are redelivered after the visibility timeout, so tasks with a long ETA or countdown can run repeatedly. Use database-backed schedules for long delays.
- Firing is at-least-once. Make jobs idempotent, add jitter against top-of-hour spikes, and define what happens to missed runs.

## Real-time delivery to clients

| Transport | Use | Cost |
|---|---|---|
| Long polling | Simplest fallback | Request overhead, held connections |
| Server-sent events (SSE) | One-way server to client; automatic reconnect and `Last-Event-ID` resume | No client-to-server channel; HTTP/1.1 per-server connection limits |
| WebSocket | Two-way, frequent messages | Stateful connections; you build resume and draining |
| Mobile push (APNs, FCM) | Backgrounded or offline devices | Best-effort; acceptance is not delivery |

Shape: connection gateways hold sockets and subscriptions; a pub/sub or channel tier routes events to gateways (consistent hashing helps place channels).

- **Reconnect storms** after a deploy or outage: jittered backoff and gradual draining.
- **Gaps:** number messages and offer a catch-up API from a client cursor. Durable storage is the truth; the socket is only a hint.
- **Huge channels:** fan-out cost per message grows with members; shard or batch.

## Changed since the 2017 primer

The primer covers message queues, task queues and back pressure. Add:
- Partitioned, replayable logs as a primitive beside queues.
- Delivery semantics, idempotency keys, inbox dedup, and the real scope of "exactly-once".
- The dual-write problem, outbox and CDC.
- Sagas instead of cross-service 2PC; durable workflow engines instead of many hand-built queue chains.
- Stream processing: event time, watermarks, checkpoints.
- Back pressure widened to shedding, retry budgets, DLQs, lag and backlog recovery.
- Ordering, hot keys and real-time client delivery.
- Products moved: Kafka dropped ZooKeeper and gained share groups; RabbitMQ 4 removed mirrored queues.

## Interview one-liners

- "Exactly-once is at-least-once with an idempotent receiver."
- "Kafka's exactly-once ends at Kafka's boundary."
- "The partition key is your scaling decision."
- "Do not dual-write; use an outbox."
- "Compensation is a new action, not a rollback."
- "Alert on message age."
- "The socket is a hint; the cursor is the truth."
- "Push for the many, pull for the famous."

## Volatile facts (verify before quoting)

| Fact | As of | Source |
|---|---|---|
| Kafka 4.0 removed ZooKeeper (KRaft only); brokers need Java 17+, clients 11+ | Mar 2025 | https://kafka.apache.org/blog/2025/03/18/apache-kafka-4.0.0-release-announcement/ |
| New consumer rebalance protocol GA in 4.0; opt in with `group.protocol=consumer` | 2025 | https://www.confluent.io/blog/kip-848-consumer-rebalance-protocol/ |
| Share groups production-ready in 4.2 | Feb 2026 | https://kafka.apache.org/blog/2026/02/17/apache-kafka-4.2.0-release-announcement/ |
| 4.4 added share-group DLQ (needs `share.version` 2) | Oct 2026 | https://kafka.apache.org/blog/2026/10/22/apache-kafka-4.4.0-release-announcement/ |
| Share group defaults: 30 s lock, about 5 delivery attempts | Jan 2026 | https://cwiki.apache.org/confluence/display/KAFKA/KIP-932%3A+Queues+for+Kafka |
| Tiered storage GA since 3.9; no compacted topics; 4.3.2 fixed a deletion bug (KAFKA-20732) | Dec 2026 | https://kafka.apache.org/43/getting-started/upgrade/ |
| Diskless topics (KIP-1150) accepted, not shipped | Mar 2026 | https://aiven.io/blog/kip-1150-accepted-and-the-road-ahead |
| SQS FIFO dedup window 5 minutes | Dec 2026 | https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/using-messagededuplicationid-property.html |
| SQS: 1 MiB message; retention 4 days default, 14 max; visibility 30 s default, 12 h max; delay 15 min max | Dec 2026 | https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages |
| SQS FIFO: 300 calls/s per API action per partition (3,000 msg/s batched) without high-throughput mode; up to 70,000 TPS with it, region-dependent | Dec 2026 | https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages |
| Kinesis provisioned shard: in 1 MB/s or 1,000 records/s, out 2 MB/s; records to 10 MiB; retention to 365 days | Dec 2026 | https://docs.aws.amazon.com/streams/latest/dev/service-sizes-and-limits.html |
| Kinesis queues over on-demand streams: per-record ack, at-least-once, no write-order guarantee | Dec 2026 | https://docs.aws.amazon.com/streams/latest/dev/consuming-with-queues.html |
| Pub/Sub exactly-once: pull subscriptions only, within a region; publisher retries can still duplicate | Dec 2026 | https://docs.cloud.google.com/pubsub/docs/exactly-once-delivery |
| Pub/Sub ordering: per key within a publish region, 1 MBps per key; dead-lettering can break order | Dec 2026 | https://docs.cloud.google.com/pubsub/docs/ordering |
| Pub/Sub Lite shuts down 2027-01-31 | Dec 2026 | https://docs.cloud.google.com/pubsub/lite/docs |
| RabbitMQ 4 quorum queues: 3 members and delivery limit 20 by default; dead-lettering at-most-once unless opted up; 4.3 added delayed retry, 4.4 delayed delivery | Dec 2026 | https://www.rabbitmq.com/docs/quorum-queues |
| NATS 2.12.1: acknowledged writes lost under faults; may be fixed later | Dec 2025 | https://jepsen.io/analyses/nats-2.12.1 |
| Temporal: 51,200 history events or 50 MB; 2 MB payloads | Dec 2026 | https://docs.temporal.io/workflow-execution/limits |
| Step Functions Standard: 1 year, 25,000 events, 256 KiB state, exactly-once workflow execution (configured retries re-run tasks). Express: 5 min; async at-least-once, sync at-most-once | Dec 2026 | https://docs.aws.amazon.com/step-functions/latest/dg/choosing-workflow-type.html |
| Lambda durable functions: Python and Node at launch, suspend up to a year | Dec 2025 | https://aws.amazon.com/about-aws/whats-new/2025/12/lambda-durable-multi-step-applications-ai-workflows |
| Spark real-time mode: 4.1 stateless only; docs list aggregations, dedup and JVM `transformWithState` from 4.3; no stream-stream joins (4.3 release status unverified) | Dec 2026 | https://apache.googlesource.com/spark/+show/master/docs/streaming/real-time-mode.md |
| Celery Redis visibility timeout defaults to 1 h | Celery 5.7 docs | https://docs.celeryq.dev/en/stable/getting-started/backends-and-brokers/redis.html |
| FCM message lifespan up to 28 days (default four weeks) | Dec 2026 | https://firebase.google.com/docs/cloud-messaging/customize-messages/setting-message-lifespan |

## Sources

- https://kafka.apache.org/41/design/design/
- https://kafka.apache.org/41/operations/tiered-storage/
- https://www.confluent.io/blog/how-choose-number-topics-partitions-kafka-cluster/
- https://www.confluent.io/blog/exactly-once-semantics-are-possible-heres-how-apache-kafka-does-it/
- https://docs.redhat.com/en/documentation/red_hat_streams_for_apache_kafka/2.2/html/kafka_configuration_tuning/con-producer-config-properties-str
- https://docs.warpstream.com/warpstream/overview/architecture
- https://www.rabbitmq.com/docs/streams
- https://docs.nats.io/nats-concepts/jetstream
- https://redis.io/docs/latest/develop/data-types/streams/
- https://github.com/tembo-io/pgmq
- https://stripe.com/blog/idempotency
- https://microservices.io/patterns/communication-style/idempotent-consumer.html
- https://microservices.io/patterns/data/transactional-outbox.html
- https://microservices.io/patterns/data/saga.html
- https://debezium.io/blog/2019/02/19/reliable-microservices-data-exchange-with-the-outbox-pattern/
- https://morling.dev/blog/mastering-postgres-replication-slots
- https://encore.dev/articles/postgres-job-queue-skip-locked
- https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing
- https://martinfowler.com/bliki/CQRS.html
- https://www.inngest.com/blog/when-a-queue-isnt-enough
- https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/time/
- https://flink.apache.org/2018/02/28/an-overview-of-end-to-end-exactly-once-processing-in-apache-flink-with-apache-kafka-too/
- https://www.oreilly.com/radar/questioning-the-lambda-architecture/
- https://builder.aws.com/content/3Eun1EEyX6p2e3VYNyRLSJzLuMV/using-load-shedding-to-avoid-overload
- https://builder.aws.com/content/3EuRcgkTP1MI0c7zM8W6HL3WIqA/avoiding-insurmountable-queue-backlogs
- https://www.uber.com/blog/reliable-reprocessing/
- https://html.spec.whatwg.org/multipage/server-sent-events.html
- https://slack.engineering/real-time-messaging/
