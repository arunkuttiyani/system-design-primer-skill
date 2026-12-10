# Back-of-the-envelope estimation

Last reviewed: December 2026.

Open this when a design needs traffic, storage, latency, availability, capacity or cost numbers, or when you must check someone else's. Ask whether the user wants the math before spending time on it.

Labels: **measured**; **projection** (trend extrapolation); **target** (vendor design goal); **heuristic** (planning assumption, never quote it as fact); **(unverified)** (secondary source).

## Decision table

| Need | Default | Choose otherwise when |
|---|---|---|
| Precision | One or two significant figures | Billing or a contract: use real invoices and load tests |
| Peak traffic | 3x average, stated | Launches, ticket sales, push blasts: 10x or more |
| Per-node capacity | 50% of a relevant benchmark | You measured your own workload |
| Cache size | 20% of the daily working set | Real traces show other skew |
| Availability | Multiply hard dependencies | Redundant copies: parallel formula plus a common-mode term |
| Cost | Find the dominant term first | Commitments or negotiated rates change the ranking |

## Method

1. **Assumptions:** daily active users (DAU), actions per user, read:write ratio, object size, retention, peak factor.
2. **Traffic:** average/s = daily count / 86,400; peak = average x factor.
3. **Storage:** writes/day x bytes x days. For self-managed stores only, add replication, indexes and compression.
4. **Bandwidth:** peak/s x response bytes, x8 for bits.
5. **Memory:** hot entries x bytes per entry plus overhead.
6. **Nodes:** peak / (benchmark x 0.5), round up, at least N+1, spread over three zones.
7. **Concurrency (Little's law):** in-flight = arrival rate x latency.
8. **Cost:** storage, egress, requests, compute.
9. **Check** against quotas per partition, prefix and table, and against published scale (see Volatile facts). A design claiming millions of writes per second needs a justification.
10. **Decide:** one node, replicas, shards, cache, object store or queue.

Failure modes: planning on averages, ignoring skew, mixing bits and bytes, replicating S3 or DynamoDB billed bytes by 3 (redundancy is in the price), and quoting a benchmark without its conditions.

## Shortcuts and powers of two

| Quantity | Exact | Use |
|---|---|---|
| Seconds per day | 86,400 | 10^5 (rates come out 14% low) |
| Seconds per 30-day month | 2,592,000 | 2.5 million |
| Seconds per year | 31,536,000 | 3 x 10^7 |
| 1M requests/day | 11.6/s | 12/s |
| 100M requests/day | 1,157/s | 1.2k/s |
| 1B requests/day | 11,574/s | 12k/s |
| 1B requests/month | 386/s | 400/s |

So 1 req/s is about 2.5M a month and 40 req/s about 100M.

| Power | Value | Roughly |
|---|---|---|
| 2^7, 2^8 | 128, 256 | |
| 2^10 | 1,024 | thousand, KB |
| 2^16 | 65,536 | 64 KB |
| 2^20 | 1,048,576 | million, MB |
| 2^30 | 1,073,741,824 | billion, GB |
| 2^32 | 4,294,967,296 | 4 GB |
| 2^40 | 1.1 x 10^12 | TB |
| 2^50 | 1.1 x 10^15 | PB |
| 2^64 | 1.8 x 10^19 | |

Seven base62 characters give 62^7 = 3.5 x 10^12 keys.

**Peak-to-average:** one-region consumer apps 2-4x daily, B2B in one time zone 3-5x, spikes 10x or more (all heuristic). Global aggregates are flatter (Cloudflare 1.6x). Then choose: absorb the spike in a queue, shed it, or pre-provision.

**80/20:** assume 20% of keys get 80% of reads (heuristic). One viral key needs its own plan.

## Latency

Quote orders of magnitude; copies of the classic table disagree.

### Chip and node

| Operation | Plan with | Range, conditions | Basis |
|---|---|---|---|
| L1 cache reference | 1 ns | | projection (2020) |
| L2 cache reference | 4 ns | 3-5 ns | projection |
| L3 cache reference | 10 ns | slower on large server parts | third-party measurement (unverified) |
| DRAM random access | 100 ns | to about 200 ns across sockets or core clusters | third-party measurement (unverified) |
| Read 1 MB from memory | 3 us | sequential | projection |
| Local NVMe 4 KB random read | 20-100 us | 16 us projected; cloud drives are slower | projection; range heuristic |
| Read 1 MB from SSD | 50-300 us | 3-20 GB/s | heuristic |
| Network SSD, io2 class | under 0.5 ms average | 16 KiB I/O | target |
| Network SSD, gp3 class | low single-digit ms | much worse when IOPS-saturated | heuristic for single zone |
| HDD seek | 5-10 ms | | projection 6 ms |

### Network

| Path (round trip) | Plan with | Conditions | Basis |
|---|---|---|---|
| Same zone | 0.25-0.6 ms | medians, AWS 270 us (p99 395 us), Azure 595 us | measured 2023 |
| Cross-zone | 0.5-1.3 ms | AWS 555 us (p99 755 us), Azure 1.31 ms (p99 4.9 ms) | measured 2023 |
| Nearby regions | 8-30 ms | Azure P50, 30 days to July 2026 | measured |
| Across a continent | 60-75 ms | US East to US West | measured, same set |
| Transatlantic | 80-90 ms | | measured |
| Transpacific | 100-160 ms | US West or East to Japan | measured |
| Europe to Asia | 165-235 ms | | measured |
| Farthest pairs | 200-265 ms | | measured |

Light in fibre covers about 200 km per ms, so round-trip time is **at least 1 ms per 100 km** of path. No hardware removes that from a synchronous cross-region commit.

| Connection step | Cost |
|---|---|
| TCP handshake | 1 round trip |
| TLS 1.3 full handshake | 1 more (TLS 1.2: 2) |
| QUIC, new connection | 1 combined; 0-RTT on resumption (replayable) |
| Cold HTTPS request | DNS plus about 3 round trips |
| Reused connection | 1 round trip |
| DNS lookup | cached under 1 ms; uncached about 20-120 ms (heuristic) |

### Services, same region

| Operation | Plan with | Basis |
|---|---|---|
| Redis, Valkey or Memcached get | 0.2-1 ms including network | docs; network dominates |
| Postgres or MySQL indexed point read | 1-5 ms | heuristic |
| Postgres durable write under load | 10-50 ms p99; 100+ ms disk-bound | vendor benchmark 2026, p99 13-118 ms |
| Kafka produce, acks=all, replication 3 | p99 about 5 ms at one third of peak load | vendor benchmark 2020 |
| DynamoDB get or put | single-digit ms | target |
| S3 Express One Zone | single-digit ms | target |
| S3 Standard first byte | about 100-200 ms; small-object medians often lower | docs |
| Hosted frontier LLM | first token about 1 s, then about 20 ms per token | community figure (unverified) |

## Component throughput

Payload, hit rate, durability and hardware change these severalfold. **Plan at 30-50% of a benchmark** (heuristic).

| Component | Benchmark point and conditions | Plan with (heuristic) |
|---|---|---|
| NGINX, per core | HTTP 145k req/s (0 KB), HTTPS 72k; about 430 new TLS connections/s; 2017 hardware | 10-30k proxied req/s; size handshakes separately |
| Envoy sidecar | about 0.2 vCPU per 1,000 req/s (Istio 1.24, 1 KB, mTLS) | 3-10k req/s per vCPU |
| Valkey | 1.19M SET/s (8.0 RC, 16 vCPU, 9 I/O threads, 512 B) | 100-200k ops/s per shard unpipelined |
| Memcached | 200,000+ req/s, undated wiki | 200k-1M ops/s |
| Postgres writes | 5k-29k TPS, pgbench, 16 vCPU, 64 GiB; gp3 low end, local NVMe high (vendor-run) | 5-10k write TPS |
| Postgres disk-bound updates | 16,030 TPS on local NVMe vs 1,734 on gp3 at 3,000 IOPS | IOPS sets the limit |
| Postgres cached point reads | about 10k/s per vCPU (second-hand, unverified) | 5-10k per vCPU |
| MySQL 8.4 | about 13k TPS, 40-core server, data fits memory; about 530 TPS with a 2 GB pool | cache fit changes results 25x |
| Kafka | 605 MB/s produce, 3 brokers, replication 3, 1 KB messages (2020) | 50-200 MB/s per broker; 5-10 MB/s per partition |
| Elasticsearch | no portable figure | shards 10-50 GB, under 200M documents; ingest 5-30 MB/s per data node |
| ClickHouse | 2.1M rows/s, one third-party test (unverified) | hundreds of thousands of rows/s; batch 10k-100k |
| ScyllaDB, 3 x 16 vCPU, quorum | cluster: 289k writes/s, 219k disk reads/s (vendor test 2026) | halve it; payload not stated |
| Lambda | 10 synchronous req/s per environment | concurrency = req/s x duration |

Partitions needed = max(target / per-partition producer rate, target / consumer rate).

**Bandwidth** (as of December 2026): small general-purpose cloud instances list "up to" about 12.5 Gbps and large sizes tens of Gbps or more (unverified), storage-dense ones 75-200 Gbps, 8-GPU nodes 3,200 Gbps (unverified). One flow is still capped. PCIe 5.0 drives read about 14 GB/s sequentially. H100 memory moves 3.35 TB/s, B200 about 8 TB/s.

## Cloud limits that shape designs

Exact values are in **Volatile facts**; several changed recently.

| Limit | Design consequence | If you hit it |
|---|---|---|
| Object-store requests per prefix | Spread keys over prefixes; expect throttling while scaling | CDN or cache in front |
| Key-value throughput per partition | One hot key cannot scale by adding capacity | Cache, split the key |
| Item and message size caps | Put large payloads in object storage, pass a pointer | Chunk |
| Default per-table and concurrency quotas | Request increases before launch, in the failover region too | Queue and shed |
| FIFO queue and stream shard rates | Order only within a key | More groups or shards |
| Function timeout and payload | Long or large jobs need containers | Durable workflow |
| Single network flow | Parallel connections and byte-range reads | Placement features |

## Cost orders of magnitude

As of December 2026, list prices.
**Per GB-month:** object about $0.02, block about $0.1, managed database about $0.25, managed RAM tens of dollars.
**Per GB moved:** inbound and same-zone free; cross-zone cents; internet egress about $0.05-0.09; CDN contracts lower.
**Per million requests:** reads well under $1, object writes several dollars.
**Compute:** about $0.02-0.07 per vCPU-hour; high-end GPUs several to $14 per GPU-hour.

A month is 730 compute hours or 30 traffic days. Egress and GPUs usually surprise. Cost of this shortcut: list prices overstate large committed accounts, and other clouds differ.

## Data size rules

All heuristic unless noted.

| Item | Planning size |
|---|---|
| Short post or chat message | 100-300 B payload; 300 B-1 KB stored |
| OLTP row | 200 B-1 KB; add 30-100% for indexes and overhead |
| Phone photo | 2-5 MB; web 100-500 KB; thumbnail 10-50 KB |
| Audio | speech 24-64 kbps; music 128-320 kbps |
| Video upload bitrate, 24-30 fps (YouTube guidance) | 720p 5, 1080p 8, 2160p 35-45 Mbps; 60 fps about 1.5x |
| Video delivered (Netflix upper bounds) | SD 1, HD 3, 4K 7 GB/hour |
| Bitrate to volume | 1 Mbps for an hour = 0.45 GB |
| General compression (zstd benchmark corpus) | lz4 and snappy about 2x; zstd -1 about 2.9x at 510 MB/s |
| Text, JSON, logs / JPEG, video | often 3-10x / about 1x |
| Protobuf vs JSON | often 2-5x smaller before compression |
| LLM token | about 4 characters |

Primer field sizes still work: id 8 B, timestamp 5 B, int 4 B, short link 7 B, path 255 B.

## Availability and combined SLA

365-day year, 30-day month.

| Availability | Per year | Per month | Per day |
|---|---|---|---|
| 99% | 3.65 days | 7.2 h | 14.4 min |
| 99.5% | 1.83 days | 3.6 h | 7.2 min |
| 99.9% | 8.76 h | 43.2 min | 1.44 min |
| 99.95% | 4.38 h | 21.6 min | 43.2 s |
| 99.99% | 52.6 min | 4.32 min | 8.64 s |
| 99.999% | 5.26 min | 25.9 s | 0.86 s |
| 99.9999% | 31.5 s | 2.59 s | 86 ms |

| Structure | Formula | Example |
|---|---|---|
| Serial (hard dependencies) | a1 x a2 x ... | LB 99.99 x app 99.99 x DB 99.95 = **99.93%**, about 6.1 h/year |
| Long chain | a^n | ten at 99.9% = **99.0%**, about 87 h/year |
| Redundant, independent | 1 - (1-a)^n | two at 99.9% = 99.9999% on paper |
| With common-mode failure | about 1 - (p_common + p_indep^n) | two 99% copies with 0.1% common = 99.89% |
| 2 of 3 needed | 3a^2 - 2a^3 | a = 99% gives 99.97% |

- A dependency you can run without leaves the serial product.
- Shared control planes, bad deploys and config pushes break independence; real results are far below the paper figure.
- An SLA is a refund threshold, not a prediction. Design to an SLO with margin.
- Cost: each extra nine buys more redundancy, automation and drills. See `reliability.md`.

## LLM sizing

`ai-systems.md` has the full method; the formulas match.

- Output tokens/s = peak requests/s x output tokens. Input (prefill) = peak requests/s x uncached input tokens.
- In flight = requests/s x seconds per request.
- KV memory = in flight x context tokens x bytes per token (327,680 B for Llama-3.3-70B at BF16; about half at 8-bit).
- GPUs = output tokens/s / (per-GPU rate x target utilization), then check prefill and memory, add a spare.
- Cost per million tokens = GPU $/h / (tokens/s per GPU x 3,600) x 10^6.

Per-GPU rates vary severalfold with chip, precision, context and latency target. Example 5 uses H200 and FP4-benchmarked B200 rates with short prompts; `ai-systems.md` uses a much lower rate for BF16 H100 with long prompts. Do not mix them. Cost: sizing for peak leaves GPUs idle; compare with an API quote.

## Worked examples

Prices come from Volatile facts. `case-studies.md` reuses examples 2 and 4.

### 1. URL shortener at scale

Assume 100M new links/month, 100 redirects each, 500 B/record, 5 years. (Ten times the write load of the Pastebin case.)

| Quantity | Math | Result |
|---|---|---|
| Writes | 100M / 2.592M s | 39/s, peak 116/s |
| Reads | 10B / 2.592M s | 3.9k/s, peak 11.6k/s |
| Records | 100M x 60 x 500 B | 6B rows, 3 TB logical; 11.7 TB self-managed (3 copies, 30% overhead) |
| Response traffic | peak x 500 B | 5.8 MB/s = 46 Mbps; 5 TB/month |
| Cache | 20% of 50M distinct links/day (assumed) x 500 B | 5 GB |
| Database reads | 10% miss | 1.2k/s at peak |

Monthly cost at year 5 on DynamoDB: writes $63, reads $63, storage $750, two cache nodes $256, three app servers $442, egress $450, total **about $2k**. Nothing needs hand sharding; the real problems are hot links, key generation and abuse.

### 2. Chat

Assume 50M DAU, 40 messages sent per user per day, 300 B stored, 20% connected at peak, 5% carry a 200 KB image.

| Quantity | Math | Result |
|---|---|---|
| Messages | 2B/day | 23k/s, peak 69k/s |
| Deliveries | 2 receiving devices | 46k/s, peak 139k/s |
| Text storage | 2B x 300 B | 600 GB/day, 219 TB/year; 3 copies 657 TB; 2.5x compression 263 TB |
| Connections | 50M x 20% | 10M; at 100k per gateway filled to 70%, about 143 nodes |
| Heartbeats | 10M / 30 s | 333k/s, more than the messages |
| Log traffic | peak x 300 B | 21 MB/s in, 62 MB/s replicated |
| DynamoDB writes | 60B/month x $0.625/M | $37,500/month; peak exceeds default table quota, 70+ partitions |
| Images | 100M/day x 200 KB | 600 TB/month; 7.2 PB after a year, about $152k/month |

Connections and media dominate, not text. Compare a self-run wide-column store. Partition by conversation.

### 3. Photo storage

Assume 20M uploads/day, 3 MB original plus 0.5 MB derived (four objects), 2B views/day at 200 KB, view peak 2x.

- Ingest 70 TB/day = **25.6 PB/year**; 231 uploads/s, peak 694/s = 17 Gbps of originals.
- Views 23k/s, peak 46k/s; 37 Gbps average, 74 peak. Uncached, that needs at least 5 hot prefixes; with 95% CDN hits the origin sees 2.3k/s.
- Metadata 7.3B rows/year x 500 B = 3.7 TB/year: partition within a few years.
- Monthly after one year: storage about $537k and rising; egress 12 PB on public tiers about $600k; 2.4B PUTs $12k; origin reads $1.2k.

Egress and storage dominate. Levers: AVIF or WebP, fewer variants, colder tiers for old originals, CDN contract.

### 4. Video streaming

Assume 1M peak and 400k average concurrent viewers, 5 Mbps, 4 s segments.

- Peak egress **5 Tbps**. Volume 9.6M viewer-hours/day x 2.25 GB = **21.6 PB/day**, 648 PB/month.
- At $0.05/GB that is $32M a month, so list egress is not how video ships; at an assumed $0.005 it is $3.2M.
- Edge: 100 Gbps NICs at 70% need 72 servers, about 90 with spares; 400 Gbps need 18 plus spares.
- 250k segment requests/s (double with separate audio); origin 100 Gbps at 98% CDN hits.
- A 30 Mbps rendition ladder is 13.5 GB per content hour; 10,000 hours = 135 TB per codec.

Cutting bitrate 10% cuts the delivery bill about 10%.

### 5. LLM serving

Assume 10M requests/day, 1,000 input and 300 output tokens, 70B-class model at 8-bit, peak 3x.

- 116/s average, 347/s peak: **104k output** and 347k input tokens/s at peak.
- MLPerf v5.0 Llama 2 70B server gives 4.1k tokens/s per H200, 12.3k per B200. The B200 run used FP4, so do not assume the same figure at 8-bit. Plan at half: 2,000 and 6,000 (heuristic).
- At 70% target: H200 needs 75 GPUs, so 80 (10 nodes); B200 25, so 32 (4 nodes).
- Little's law with 6 s per request: 2,100 in flight, 26 per H200, 65 per B200.
- B200 memory: 180 GB - 70 weights - 20 working = 90 GB; 1,300 tokens x 0.33 MB = 0.43 GB per sequence, so about 200 fit.
- Single-stream ceiling is roughly memory bandwidth / model bytes: 48 tokens/s on H100, 114 on B200.
- Monthly: 80 x $5.99 x 730 = $350k; 32 x $9.29 x 730 = $217k. For 90B output tokens that is $3.90 or $2.40 per million, input folded in.

The dearer GPU is cheaper per token only if, at your precision, it delivers more than about 1.55x the H200 rate ($9.29 / $5.99). If your prompts differ from the benchmark's, size prefill separately; add a spare node and check availability.

## The eight primer problems

Averages with 2.5M s/month. Designs are in `case-studies.md`.

| Problem | Key assumptions | Storage | Rates |
|---|---|---|---|
| Pastebin | 10M writes, 100M reads/month, 1.27 KB | 12.7 GB/month, about 450 GB and 360M links in 3 years | 4 writes/s, 40 reads/s |
| Twitter | 500M tweets/day, fan-out 10, 250B reads and 10B searches/month, 10 KB | 150 TB/month, 5.4 PB | 6k tweets/s, 60k deliveries/s, 100k reads/s, 4k searches/s |
| Web crawler | 4B crawls/month, 500 KB; 100B searches | 2 PB/month, 72 PB | 1.6k pages/s, 40k searches/s |
| Mint | 10M users, 5B transactions, 500M reads/month, 50 B | 250 GB/month, 9 TB | 2k writes/s, 200 reads/s |
| Social graph | 100M users, 50 friends, 1B searches/month | 5B edge entries | 400 searches/s |
| Query cache | 10B queries/month, 270 B | 2.7 TB/month if all unique | 4k req/s |
| Sales rank | 1B transactions, 100B reads/month, 40 B | 40 GB/month, 1.44 TB | 400 writes/s, 40k reads/s |
| Scaling on AWS | 1B writes, 100B reads/month, 1 KB | 1 TB/month, 36 TB | 400 writes/s, 40k reads/s |

## Changed since the 2017 primer

| Primer | Now |
|---|---|
| SSD 4 KB read 150 us | tens of us local NVMe; about 0.5 ms or more on network disks |
| SSD 1 GB/s | several GB/s per local drive |
| 1 MB from memory 250 us | about 3 us (projection) |
| 1 Gbps network | tens of Gbps common; single flows capped |
| Zippy 1 KB 10 us | about 2 us |
| HDD as a serving tier | mostly bulk storage |
| One datacenter round trip, 500 us | zone, cross-zone and region figures |

Still right: cache and DRAM orders of magnitude, about 150 ms intercontinental, powers of two. Missing then: managed services, quotas, prices, GPUs, combined SLA math.

## Interview one-liners

- "A day is about 10^5 seconds; a billion a month is 400 a second."
- "I plan at half the benchmark and keep N+1."
- "Concurrency is throughput times latency."
- "Hard dependencies multiply; redundancy only counts if failures are independent."
- "Distance is a latency floor: 1 ms per 100 km, round trip."
- "Which cost term dominates? Optimize that one."
- "Averages hide peaks and hot keys."

## Volatile facts (verify before quoting)

AWS us-east-1 unless stated.

| Fact | As of | Source URL |
|---|---|---|
| S3: at least 3,500 writes/s and 11,000 reads/s per partitioned prefix | Dec 2026 | https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance.html |
| S3: object up to 48.8 TiB; 10,000 parts of 5 MiB-5 GiB | Dec 2026 | https://docs.aws.amazon.com/AmazonS3/latest/userguide/qfacts.html |
| DynamoDB: 400 KB item; 3,000 read and 1,000 write units/s per partition | Dec 2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-design.html |
| DynamoDB: default 40,000 read and write units per table | Dec 2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ServiceQuotas.html |
| SQS message up to 1 MiB (unverified) | Aug 2025 | https://aws.amazon.com/about-aws/whats-new/2025/08/amazon-sqs-max-payload-size-1mib |
| SQS: 120,000 in flight, 14 days; FIFO 300 TPS, 3,000 batched, up to 70,000 high-throughput | Dec 2026 | https://docs.aws.amazon.com/general/latest/gr/sqs-service.html |
| Kinesis shard: 1 MB/s or 1,000 records/s in, 2 MB/s out | Dec 2026 | https://docs.aws.amazon.com/streams/latest/dev/service-sizes-and-limits.html |
| Lambda: 1,000 concurrency default, 128-10,240 MB, 6 MB sync payload | Dec 2026 | https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html |
| Lambda on-demand timeout 1,800 s | Nov 2026 | https://aws.amazon.com/blogs/compute/announcing-30-minute-timeout-for-on-demand-aws-lambda-event-functions/ |
| EC2 single flow 5 Gbps; 10 in cluster placement, 25 with ENA Express | Dec 2026 | https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-network-bandwidth.html |
| EBS maxima: gp3 80,000 IOPS, 2,000 MiB/s; io2 256,000, 4,000 MiB/s | Dec 2026 | https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html |
| S3 Standard $0.023/GB-month first 50 TB, $0.022 next 450 TB, then $0.021 (unverified) | Dec 2026 | https://cloudian.com/blog/5-components-of-aws-s3-storage-pricing/ |
| S3 GET $0.40/M; PUT $5/M (PUT unverified) | Dec 2026 | https://aws.amazon.com/s3/pricing/ |
| R2 $0.0185/GB-month, zero egress, $4.50 and $0.36/M operations | Dec 2026 | https://developers.cloudflare.com/r2/pricing/ |
| EBS gp3 $0.08, io2 $0.125 plus IOPS | Dec 2026 | https://aws.amazon.com/ebs/pricing/ |
| DynamoDB $0.25/GB-month; $0.625/M write, $0.125/M read units | Dec 2026 | https://aws.amazon.com/dynamodb/pricing/on-demand/ |
| ElastiCache cache.r7g.large $0.175/h; serverless Valkey $0.084/GB-hour | Dec 2026 | https://aws.amazon.com/elasticache/pricing/ |
| Internet egress $0.09/GB first 10 TB, $0.085 next 40, $0.07 next 100, then $0.05 (unverified) | Dec 2026 | https://egresscost.com/aws/s3-egress-pricing |
| Cross-zone $0.01/GB each direction; NAT $0.045/GB and /hour | Dec 2026 | https://aws.amazon.com/vpc/pricing/ |
| Lambda $0.20/M requests, $0.0000166667/GB-s | Dec 2026 | https://aws.amazon.com/lambda/pricing/ |
| m7i.xlarge (4 vCPU, 16 GiB) $0.2016/h (unverified) | Dec 2026 | https://instances.vantage.sh/aws/ec2/m7i.xlarge |
| Together GPU-hour: H100 $3.99, H200 $5.99, B200 $9.29 | Dec 2026 | https://www.together.ai/pricing |
| CoreWeave GPU-hour: H100 $8.07, H200 $8.14, B200 $14.38 | Dec 2026 | https://www.coreweave.com/pricing |
| EC2 SLA 99.99% region, 99.5% instance | Dec 2026 | https://aws.amazon.com/compute/sla/ |
| S3 Standard SLA 99.9% (design 99.99%, 11 nines durability) | Dec 2026 | https://aws.amazon.com/s3/sla/ |
| DynamoDB SLA 99.99%; global tables 99.999% | Dec 2026 | https://aws.amazon.com/dynamodb/sla/ |
| MLPerf v5.0, 8x H200 33,072 and 8x B200 98,443 tokens/s | 2025 | https://developer.nvidia.com/blog/nvidia-blackwell-delivers-massive-performance-leaps-in-mlperf-inference-v5-0/ |
| Cloudflare: 81M HTTP req/s average, 129M peak | 2025 | https://blog.cloudflare.com/radar-2025-year-in-review |
| Stripe peak over 152,000 transactions/min | BFCM 2025 | https://stripe.com/newsroom/news/bfcm2025 |
| Visa network capacity up to 83,000 messages/s | Oct 2025 | https://corporate.visa.com/en/sites/visa-perspectives/security-trust/inside-visa-global-commerce-engine.html |
| YouTube: over 20M uploads/day | Dec 2026 | https://blog.youtube/press/ |
| WhatsApp about 100B messages/day (unverified) | Oct 2020 | https://techcrunch.com/2020/10/29/whatsapp-is-now-delivering-roughly-100-billion-messages-a-day/ |

## Sources

- https://github.com/donnemartin/system-design-primer
- Latency: https://colin-scott.github.io/personal_website/research/interactive_latency.html , https://gist.github.com/jboner/2841832 , https://chipsandcheese.com/p/amds-zen-4-part-2-memory-subsystem-and-conclusion , https://chipsandcheese.com/p/amds-ryzen-9950x-zen-5-on-desktop , https://arxiv.org/html/2309.13169v1 , https://learn.microsoft.com/azure/networking/azure-network-latency , https://www.cs.princeton.edu/courses/archive/fall06/cos561/papers/jung02.pdf , https://sre.google/sre-book/availability-table/
- Throughput: https://blog.nginx.org/blog/testing-the-performance-of-nginx-and-nginx-plus-web-servers , https://istio.io/latest/docs/ops/deployment/performance-and-scalability/ , https://valkey.io/blog/unlock-one-million-rps-part2/ , https://github.com/memcached/memcached/wiki/Performance , https://clickhouse.com/resources/engineering/scale-postgres-increase-tps-without-sharding , https://www.percona.com/blog/2026-mysql-ecosystem-performance-benchmark-report/ , https://developer.confluent.io/learn/kafka-performance/ , https://www.confluent.io/blog/how-choose-number-topics-partitions-kafka-cluster/ , https://www.elastic.co/docs/deploy-manage/production-guidance/optimize-performance/size-shards , https://www.tinybird.co/blog-posts/1b-rows-per-second-clickhouse , https://www.scylladb.com/2026/01/22/scylladb-cloud-on-aws-i8g-and-i8ge/
- Hardware and data: https://docs.aws.amazon.com/ec2/latest/instancetypes/so.html , https://www.nvidia.com/en-us/data-center/h100/ , https://www.nvidia.com/en-us/data-center/dgx-b200/ , https://www.micron.com/products/storage/ssd/data-center-ssd/9550-ssd , https://github.com/facebook/zstd , https://support.google.com/youtube/answer/1722171 , https://help.netflix.com/en/node/87
