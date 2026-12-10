# AI and ML system design

Last reviewed: December 2026.

Open this when a design involves LLM serving, RAG, vector search, agents, model evaluation, or recommendation and other classic ML systems.

## Decision table

| Need | Default | Choose otherwise when |
|---|---|---|
| Model access | Hosted API + caching + batch | Steady high load, data control, own model: self-host |
| Serving | vLLM, continuous batching, chunked prefill | Prefix-heavy: SGLang; NVIDIA tuning: TensorRT-LLM; strict targets at scale: disaggregate |
| Autoscaling | Queue depth + KV use | Add p95 guardrail |
| Caching | Prefix, then exact | Semantic only for public FAQ traffic |
| Limits | Per-tenant tokens | Add priority tiers |
| Knowledge | Cached prompt under about 200K tokens | Larger, fresher or permissioned: RAG |
| Retrieval | BM25 + vector + rerank | Vector-only is rarely enough |
| Vector store | pgvector | Large or filter-heavy: dedicated; cold: object storage |
| ANN index | HNSW | Beyond RAM: DiskANN or IVF-PQ |
| Agents | Workflow or single agent | Multi-agent for parallel, high-value work |
| Grading | Code checks + validated LLM judge | Humans for high risk |
| Recommendations | Retrieve, rank, re-rank | No data yet: heuristics |

## LLM serving

### Phases and KV memory

- **Prefill** processes the prompt in parallel: compute-bound, sets **time to first token (TTFT)**.
- **Decode** emits one token per step, rereading weights and KV cache: memory-bandwidth-bound, sets **time per output token (TPOT)**.
- Bigger batches raise throughput and slow each user. Optimize **goodput**: requests per GPU meeting both TTFT and TPOT targets.

KV bytes per token = 2 x layers x KV heads x head_dim x bytes per element.

| Model | KV per token, BF16 |
|---|---|
| Llama-3.3-70B (80 layers, 8 KV heads, head_dim 128) | 327,680 B |
| Llama-3.1-405B | 516,096 B |
| DeepSeek-V3 (latent attention) | 70,272 B |

Concurrency is roughly leftover accelerator memory over KV per request. KV shrinkers (grouped-query attention, latent compression, sliding windows, FP8 KV, prefix sharing) cost either a different model or quality checks.

### Batching, paging, chunked prefill

- **Continuous batching:** re-form the batch every decode step. Cost: arriving long prompts can stall decodes.
- **Paged KV (PagedAttention):** fixed blocks behind a block table; near-zero fragmentation, shareable prefixes, 2-4x throughput over earlier systems (paper claim). Cost: scheduler complexity; preemption when blocks run out.
- **Chunked prefill:** mix prompt pieces into decode batches. Cost: slightly worse TTFT. Tune the per-step token budget: too small hurts TTFT, too large brings stalls back.

Use all three; benchmark engines on your own model, context and latency target.

### Prefix (KV) caching

Reuse computed KV for an identical prompt prefix.

- Engines hash full KV blocks (parent hash + tokens + extras such as `cache_salt`) and evict LRU; overhead is small at zero hit rate.
- **Order prompts stable-first:** tools, system, documents, history; timestamps, retrieved chunks and the new turn last. A changed tool definition invalidates everything after it.
- Warm before parallel fan-out; an entry may be usable only after the first response starts.
- Extra tier: pool KV in CPU DRAM and SSD (Mooncake design), trading transfer time for hit rate.
- Failure modes: a per-request ID early in the prompt gives 0% hits; on priced APIs, writes never read lose money; shared caches leak timing across tenants (salt per tenant). Skip for short or unique prompts.

### Speculation, quantization, parallelism

- **Speculative decoding:** a draft model proposes tokens, the target verifies several in one pass. For latency at low load. Cost: extra memory; gains shrink at high batch or low acceptance (monitor acceptance length).
- **Quantization:** FP8 is effectively lossless; tuned INT8 lost 1-3% in one study; 4-bit weights help latency-bound serving, while 8-bit weights and activations did better for high-throughput offline work. Cost: quality drift (rerun evals); FP4 needs newer hardware.
- **Parallelism:** tensor inside a fast-interconnect node (communication every step); pipeline across nodes (stage imbalance, hops); expert parallel for mixture-of-experts (cheap per token, memory-heavy). Use none if one GPU holds the model.

### Disaggregation and cache-aware routing

- **Disaggregation:** separate prefill and decode pools so they stop interfering and each picks its parallelism. For large models, long prompts, strict targets, high steady traffic and a fast network (llm-d and NVIDIA Dynamo are examples). Cost: KV transfer bottleneck, pool imbalance, harder autoscaling. Alternative: colocated replicas with chunked prefill (start here).
- **Cache-aware routing:** send requests to the replica with the best prefix match, subject to load; round-robin destroys locality. Cost: router needs replica state; hot prefixes overload replicas. Alternative: bounded-load consistent hashing on conversation.

### Autoscaling, overload, streaming

- GPU utilization misleads. Scale on **queue depth**, then KV-cache use, with a p95 latency guardrail (unverified: secondary sources). Scale-from-zero needs a trigger outside the model pods.
- **Cold start is minutes:** about 5 to first token in one measurement (8B model, A100). Pre-pull images, cache compile artifacts, stream weights, keep warm headroom. Cost: idle GPUs.
- Waiting grows like rho/(1-rho): 4x at 80% load, 19x at 95%. Cap admission and shed load.
- If each of 100 parallel calls is slow 1% of the time, 63% of requests hit a slow one. Hedge only short idempotent calls; it costs duplicate tokens.
- **SSE streaming:** disable proxy buffering, send keep-alives, handle mid-stream errors, cancel generation on disconnect. HTTP/1.1 browsers allow about 6 connections per host; resume needs stored events. Alternative: WebSockets for two-way, webhooks for batch.

## Capacity and cost math

### Formulas

- Output tokens/s = peak requests/s x output tokens per request.
- Prefill tokens/s = peak requests/s x uncached input tokens per request.
- In flight = requests/s x seconds per request (Little's law).
- KV memory = in flight x context tokens x KV bytes per token.
- Cost per million tokens = GPU $/hour / (tokens/s/GPU x 3,600) x 1,000,000. Cost input and output separately.

| Chip (Dec 2026, unofficial) | Memory | Bandwidth | Dense FP8 TFLOP/s |
|---|---|---|---|
| H100 | 80 GB | 3.35 TB/s | 1,979 |
| H200 | 141 GB | 4.8 TB/s | 1,979 |
| B200 | 180 GB (some cite 192) | 8 TB/s | 4,500 |

### Worked bound: one 8 x H100 node, Llama-70B BF16

- Memory: 640 GB total. Weights about 140 GB; after runtime and activation reserve, assume **400 GB for KV**.
- 400 GB / 327,680 B = about 1.22M cached tokens.
- A 32K-token request needs about 10.7 GB, so about **37** fit. An 8K request needs 2.7 GB, so about **150** fit.
- Decode step lower bound = (weights + KV read) / aggregate bandwidth. At batch 128 with 8K context: (140 + 344 GB) / 26.8 TB/s = about **18 ms**.
- So at best about 55 tokens/s per user, 7,100 per node, **about 900 per GPU**.

Context and batch can move this 10x. Never quote tokens/s without model, context, precision and per-user speed.

### Worked sizing: internal assistant on that node type

Assumptions (state them, then adjust):
- 200K daily users x 10 requests = 2M/day = 23/s average; 3x peak = **70/s**.
- 4,000 input tokens (50% prefix-cache hit), 500 output tokens.
- Planning rates per GPU: **500 output tokens/s** decode (about half the ideal bound) and **4,000 tokens/s** prefill.
- Prefill check: 70B parameters need about 141 GFLOP per token; at BF16 (about half the FP8 rate, near 990 TFLOP/s) the ideal is about 7,000 tokens/s, so 4,000 leaves margin.

| Step | Calculation | Result |
|---|---|---|
| Decode load | 70 x 500 | 35,000 tokens/s |
| Prefill load | 70 x 2,000 uncached | 140,000 tokens/s |
| GPUs for decode | 35,000 / 500 | 70 |
| GPUs for prefill | 140,000 / 4,000 | 35 |
| Nodes | 105 / 8 = 13.1, round up, add 1 spare | **15 nodes, 120 GPUs** |
| In flight | 70 x (1 s TTFT + 500 tokens / 40 per s = 13.5 s) | 945 requests |
| KV needed | 945 x 4,500 tokens x 327,680 B | about 1.39 TB |
| Nodes needed for KV alone | 1.39 TB / 400 GB = 3.5 | 4 |

Reading the result:
- Throughput binds (14 nodes before the spare), not memory (4). With long contexts it often flips.
- With zero cache hits, prefill doubles to 70 GPUs: 140 / 8 = 17.5, so 18 + 1 = 19 nodes.
- At an assumed $2.50/GPU-hour: 120 x 2.50 x 24 = **$7,200/day** for 1B output tokens, about **$7.20 per million output** with input folded in.
- That is far above the ideal $0.69 (1,000 tokens/s, always busy): peak sizing, prefill and spares leave the fleet under 30% busy on average. Compare an API quote, and quality.

### Cost levers

Caching, small models for easy work, batch APIs, quantization, speculation, autoscaling, context trimming, `max_tokens` caps. One vendor saw agents use about 4x chat tokens and multi-agent systems 15x.

Self-host only with sustained utilization, an adequate open model and an operations team. Reference point: DeepSeek reported about 1,100 output tokens/s/GPU fleet-wide on one day in February 2025, with 56% of input served from KV cache and disaggregated serving. Expect much less.

## AI gateway and caching

### Gateway

A proxy giving one API with virtual keys, tenant budgets, limits, retries, fallbacks, caching and cost telemetry (LiteLLM, Cloudflare AI Gateway). Cost: an extra hop and a shared failure point; run it replicated with shared counters. Alternative: a client library for one app and one provider.

- **Limits:** token buckets on requests **and** tokens; charge an estimate at admission, reconcile after; cap concurrency and `max_tokens`; fair queueing. Request-only limits let one tenant take the fleet.
- **Retries:** jittered backoff, honor `retry-after`, retry budgets, circuit breakers. Never retry validation or spend-cap errors; distinguish 429 types.
- **Failover:** same model elsewhere, then a tested alternate. Risk: silent quality change, so log the serving model, evaluate per route, respect data residency.
- **Model routing:** rules first. One learned router cut over 85% of cost on one benchmark, far less on others. Risk: misrouting lowers quality.
- **Telemetry per call:** tenant, route, model, input/cached/output tokens, TTFT, latency, retries, fallback, cost, trace ID. Logs hold personal data.

### Cache layers, in order

| Cache | Key | Cost / failure mode |
|---|---|---|
| Exact response | Hash of model, params, prompts, input, tenant | Low hit rate on free text; stale |
| Prefix | Identical token prefix | Write premium; small edits invalidate |
| Embedding | Content hash + model version | Must invalidate on model change |
| Semantic response | Similarity above a threshold | Wrong or stale answers, cross-tenant leaks, ignored system-prompt differences |

For semantic caching, one global threshold gives few hits or wrong answers (vCache learns per-prompt thresholds with an error bound). Shadow-test first.

## Retrieval-augmented generation (RAG)

Retrieve relevant text at query time and generate from it with citations. Ingest: parse, chunk, embed, index (vector + BM25) with metadata. Query: rewrite, hybrid retrieve, access filter, rerank, assemble, generate, verify citations.

**Skip it** under about 200K tokens: send everything as a cached prompt. Cost: every request pays for the corpus, and long context degrades accuracy, especially with distractors. Use SQL or APIs for structured data, agentic search for code.

| Stage | Default | Cost / failure mode / alternative |
|---|---|---|
| Chunking | Structure-aware, a few hundred tokens, with title path; tune on labeled queries | Split answers; no universal size; semantic chunking gains are inconsistent |
| Contextual retrieval | Prefix each chunk with 50-100 situating tokens | LLM call per chunk; cheaper: title prefixes |
| Hybrid | BM25 + vector, reciprocal rank fusion (k=60) | Two indexes to sync; tuned weighted fusion can win with about 40 labeled queries |
| Rerank | Cross-encoder on about 150, keep 20 | Latency; skip if latency is tight and stakes low |
| Freshness | Content hashes, idempotent upserts by (doc, chunk hash), tombstones, versioned indexes, a freshness target | Stale or orphaned chunks; small corpora can just rebuild |
| Access control | Metadata filter or tenant namespace inside retrieval; sync permissions fast | Permission drift leaks data. Never enforce in the prompt |

In one published test, top-20 retrieval failure fell from 5.7% (embeddings) to 3.7% with contextual embeddings, 2.9% adding BM25, 1.9% adding rerank.

**Evaluate retrieval (recall@k, nDCG) separately from generation (faithfulness, correctness, citations).** Debug retrieval before the prompt. Watch for near-miss distractors, empty retrieval (answer "not found") and instructions planted in documents.

## Vector search

Approximate nearest neighbor (ANN) trades recall for latency and memory.

| Index | Use when | Cost / failure mode |
|---|---|---|
| Exact (flat) | Small sets, ground truth | Linear in N |
| HNSW (layered graph) | Default, fits RAM | Memory-heavy, slow builds, delete maintenance |
| IVF, often + PQ | Smaller, faster builds | Lower recall per ms; retrain on drift |
| DiskANN (SSD graph) | Beyond RAM; a billion points on a 64 GB node (paper) | SSD latency, build complexity |

- **HNSW knobs:** M (recall vs memory), efConstruction (build quality), efSearch (recall vs latency).
- **Quantization:** int8 is 4x smaller, binary 32x. One benchmark kept about 99% retrieval quality with int8, 96% with binary plus rescoring (92.5% without). Loss is model-dependent; keep full vectors for rescoring.
- **Filtering:** post-filtering returns too few; pre-filtering is exact but slow; filtered graphs can disconnect under strict combined filters. Iterative scans continue until enough rows match.
- **Store:** pgvector stays transactional with your data (rule of thumb: up to low tens of millions). Dedicated engines add filtering and sharding but need syncing; object storage is cheaper and slower.
- **Memory:** N x (dims x bytes + about 150 B graph) x replicas, plus 25%. 50M x 1024-d, 2 replicas: about 147 GB int8, 531 GB float32.
- **Tune** recall@10 vs p99 against exact search, with filters on.
- **Model upgrades** need re-embedding into a second index, then comparison and switch. Never mix versions.

## Agents

**Workflows** follow coded paths (chain, route, parallelize, orchestrator-workers, evaluator-optimizer). **Agents** choose their own steps. Use the simplest that works; agents cost more and are harder to test.

| Block | Practice | Cost / failure mode |
|---|---|---|
| Tools | Few, task-shaped, namespaced; concise paginated output; actionable errors | Too many confuse selection and bloat context |
| MCP | Standard protocol for tools, resources, prompts; stateless (as of Jul 2026), so servers scale behind plain load balancers | Third-party tool descriptions are untrusted; native function calling suffices for your own tools |
| Multi-agent | Orchestrator + parallel subagents; beat one agent by 90% on one research eval | About 15x chat tokens; coordination errors |
| Memory | Compaction, notes files, subagent summaries, just-in-time retrieval | Lossy or poisoned memory; needs write and deletion rules |
| Durability | Checkpoint or replay history (Temporal, LangGraph) | Versioning in-flight runs; short tasks can just restart |
| Idempotency | Key on every state change, replay returns prior result; propose-then-commit if irreversible | Dedupe storage and tool support |
| Sandbox | MicroVM or OS sandbox limiting **both** filesystem and network | Startup latency; gVisor is lighter |
| Approval | Durable pause with a diff before irreversible or external actions | Latency, approval fatigue |
| Budgets | Cap steps, tokens, dollars, time; cheap models for subtasks | Hard stops strand work; escalate |

Failures: loops (detect repeats), error cascades (structured errors, backoff), false success (grade the end state).

## Evaluation, monitoring, guardrails

### Evals

- **Offline:** read 20-50 outputs, name failure modes, automate recurring ones. Binary pass/fail; code checks first, LLM judge for subjective cases. Rerun on every prompt, model, retriever or tool change; add production failures.
- **LLM judges** have position, verbosity and self-preference bias. Measure true-positive and true-negative rates on your labels. Human review is the slow, costly alternative.
- **Online:** shadow, canary, A/B with latency, cost, escalation and thumbs-down guardrails.
- **Monitor quality continuously** per route and hardware pool; infrastructure bugs can corrupt output while latency stays green. Cost: judge tokens, noisy signals.
- **Feedback loop:** log prompt version, chunk IDs, model, tool calls, outputs, experiment arm and user signals (edits, accept/reject, re-ask). Label failures plus a random sample, add to evals; fine-tune last.

### Guardrails, injection, privacy

- Input/output moderation, PII redaction, schema and tool-argument policy checks. Cost: latency, false positives, bypasses.
- Treat documents, web pages, tool output and tool descriptions as **data**; models cannot reliably separate them from instructions. Classifiers are a speed bump, not a boundary.
- **Lethal trifecta:** private data + untrusted content + external communication. Remove one.
- **Rule of Two:** at most two of untrusted input, sensitive access, and state change or external communication; otherwise require approval or a fresh session. Cost: autonomy.
- **Stronger designs:** privileged planner plus quarantined reader; control and data-flow enforcement (CaMeL). Cost: flexibility, engineering.
- **Privacy:** personal data hides in logs, indexes, caches, memory, training sets, backups and provider retention. Keep source-to-chunk lineage so deletion reaches them. Isolate tenants in indexes and cache keys.

## Classic ML systems

### Recommendation and ranking

| Stage | Job | Cost / failure mode |
|---|---|---|
| Retrieval | Millions to about a thousand: two-tower + ANN, trending, social | Items missed here never return |
| Ranking | Rich features, multi-task model, down to dozens | Latency; wrong proxy objective |
| Re-ranking | Diversity, freshness, policy | Trades short-term clicks |

- Two-tower: item embeddings offline, user tower online, one embedding space, so version model and index together.
- In search, add embedding retrieval alongside the inverted index and tune retrieval and ranking end to end.
- Cold start and self-reinforcing feedback need exploration and content features. Without data, use popularity or rules.

### Features, skew, pipelines

- **Feature store:** offline training and online serving stores from one definition; point-in-time joins stop leakage. Cost: another platform; for one model, logging served features may suffice.
- **Training-serving skew:** train on features logged at serving time, share transformation code, monitor staleness, shadow before launch.
- **Embedding pipelines:** batch the catalog, stream new items, key by model version, dual-index on migration.
- **Training and registry:** reproducible runs with data snapshots and checkpoints, lineage, offline gate, shadow, canary, A/B, rollback.
- **Batch inference** where latency allows: cheaper and simpler, but predictions go stale.

## Interview outlines

### 1. ChatGPT-style assistant

- **Load (assumed):** 200M daily users x 10 = 2B messages/day = 23K/s, 70K/s peak; 400 output tokens each = 9M tokens/s average, 28M peak. At 1,000 tokens/s/GPU: 9K / 28K GPUs; at 5,000: 2K / 6K.
- **Path:** client (SSE), edge, gateway, conversation service, model router, KV-aware inference fleet, output filter.
- **State:** conversations sharded by user; KV is a rebuildable cache.
- **Serving:** the techniques above, with pools per model and priority.
- **Failures:** bounded queues, shed free tier first, multi-region, smaller-model fallback, regenerate broken streams from history.
- **Close with:** moderation, canaries, per-route evals, cost.

### 2. Enterprise RAG chatbot

- **Assume:** 50M chunks, 50K queries/day (peak 5/s), per-document permissions, 10-minute freshness, TTFT under 1.5 s.
- **Size:** 1024-d vectors: 205 GB float32, 51 GB int8, 6.4 GB binary, before graph and replicas. 8K in + 500 out = 400M/25M tokens/day; at an illustrative $2/$10 per million, $800 + $250 = $1,050/day uncached. Generation drives cost.
- **Ingest:** connectors, change hashes, chunk, batch embed, upsert vector + BM25 with groups and version, tombstones, fast path for permission changes.
- **Query:** resolve groups, filtered hybrid top 150, rerank to 20, cite, verify, stream.
- **Failures:** leakage (test with adversarial users), staleness, injected documents, no evidence.
- **Evals:** 200-500 gold questions; recall@20 first, then faithfulness.
- **Semantic search variant:** drop generation, add business boosts, return 10; track nDCG@10 and reformulation rate.

### 3. AI coding agent

- **Loop:** plan, search, edit, test, repeat within budget, show a diff.
- **Context:** syntax-aware index per repository plus grep and language server; Merkle sync; compaction and subagents.
- **Execution:** OS sandbox or one microVM per cloud task; egress allow-list; scoped secrets; durable orchestration; patches checked against a base hash.
- **Cost:** 100K context x 30 steps = 3M input tokens: $6 uncached at $2/M; about $0.30-0.60 with cache reads at 0.05-0.1x, plus writes and output.
- **Safety:** code execution + private repo + web or issue text breaks the Rule of Two. Block network by default; approve pushes and installs.
- **Evals:** executable tasks, end-state grading, cost per solved task; online accept and revert rates.

### 4. Recommendation system

- **Assume:** 100M daily users x 10 loads = 12K/s, 40K/s peak; 100M items; p99 under 200 ms.
- **Load:** 1,000 candidates x 40K/s = 40M scorings/s, so batch scoring and consider a pre-ranker. 128-d float32 item vectors are 51 GB per copy.
- **Path:** ANN plus trending and social retrieval, feature lookup, multi-task ranker, diversity and policy re-rank.
- **Data:** log impressions, served features, outcomes; retrain as freshness decays.
- **Failures:** slow feature store or ranker: serve cached or popular items.
- **Rollout:** recall@k and nDCG offline, shadow, canary, A/B on long-term metrics.

## Changed since the 2017 primer

The primer's building blocks still apply. New:

- Capacity, limits, price and scaling are counted in **tokens**.
- **Accelerator memory and bandwidth** are the scarce resources; latency splits into TTFT and TPOT.
- New caches: prefix/KV, semantic, embedding.
- Search is lexical plus vector plus rerank.
- Agents need durable state, idempotent tools, sandboxes and approvals.
- Correctness is statistical, so evals are operations.
- Prompt injection needs architectural defenses.

## Interview one-liners

- "Prefill is compute-bound; decode is bandwidth-bound."
- "Cache the prefix, not the answer."
- "Scale on queue depth; GPU utilization lies."
- "Vectors alone are a demo; add BM25 and a reranker."
- "Debug retrieval before the prompt."
- "Every state-changing tool gets an idempotency key."
- "Injection is an architecture problem: remove a leg."
- "Design deletion before launch, vectors included."

## Volatile facts (verify before quoting)

| Fact | As of | Source URL |
|---|---|---|
| Anthropic cache write 1.25x base input (5 min) or 2x (1 h); read 0.1x, or 0.05x on Opus/Sonnet 5.5; batch 50% off, stacking | Dec 2026 | https://platform.claude.com/docs/en/about-claude/pricing |
| Input/output per million: Sonnet 5.5 $2/$10; Opus 5.5 $4/$20; Haiku 5.5 $0.10/$0.50 (prompts up to 100K) | Dec 2026 | https://platform.claude.com/docs/en/about-claude/pricing |
| Anthropic: cached reads excluded from input limits; ramp limits apply; spend-cap 429 has no `retry-after` | Dec 2026 | https://platform.claude.com/docs/en/api/rate-limits |
| Chip specs in the table above | 2026 | https://inferencex.semianalysis.com/gpu-specs |
| MCP spec revision 2026-07-28: stateless core, Tasks as extension, SSE resumption removed, Roots/Sampling/Logging deprecated | Jul 2026 | https://modelcontextprotocol.io/specification/2026-07-28/changelog |
| pgvector indexes up to 2,000 dims (`vector`), 4,000 (`halfvec`); HNSW defaults M 16, efConstruction 64, efSearch 40; iterative scans since 0.8 | Dec 2026 | https://github.com/pgvector/pgvector |
| EU AI Act high-risk duties from 2 Dec 2027 (stand-alone) and 2 Aug 2028 (product-embedded); other duties have their own dates (unverified: law-firm summary) | Jul 2026 | https://www.lewissilkin.com/insights/2026/07/27/the-digital-omnibus-on-ai-enters-into-force-today-102nedo |

## Sources

- https://arxiv.org/abs/2309.06180
- https://www.usenix.org/conference/osdi22/presentation/yu
- https://www.usenix.org/conference/osdi24/presentation/agrawal
- https://arxiv.org/abs/2401.09670
- https://arxiv.org/abs/2407.00079
- https://arxiv.org/pdf/2312.07104
- https://docs.vllm.ai/en/latest/design/prefix_caching.html
- https://platform.claude.com/docs/en/build-with-claude/prompt-caching
- https://vllm.ai/blog/2025-01-27-v1-alpha-release
- https://docs.vllm.ai/en/latest/serving/parallelism_scaling.html
- https://nvidia.github.io/TensorRT-LLM/advanced/gpt-attention.html
- https://arxiv.org/html/2503.01840v3
- https://arxiv.org/html/2411.02355v3
- https://arxiv.org/html/2505.09343
- https://huggingface.co/unsloth/Llama-3.3-70B-Instruct/raw/main/config.json
- https://newsletter.semianalysis.com/p/inferencemax-open-source-inference
- https://developers.redhat.com/articles/2025/08/19/getting-started-llm-d-distributed-ai-inference
- https://gateway-api-inference-extension.sigs.k8s.io/
- https://docs.nvidia.com/dynamo/latest/architecture/architecture.html
- https://docs.aws.amazon.com/eks/latest/userguide/ml-inference-autoscaling.md
- https://developers.redhat.com/articles/2025/11/26/autoscaling-vllm-openshift-ai-model-serving
- https://techcommunity.microsoft.com/blog/linuxandopensourceblog/dissecting-llm-container-cold-start-where-the-time-actually-goes/4508831
- https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events
- https://research.google/pubs/the-tail-at-scale/
- https://raw.githubusercontent.com/deepseek-ai/open-infra-index/main/202502OpenSourceWeek/day_6_one_more_thing_deepseekV3R1_inference_system_overview.md
- https://docs.litellm.ai/docs/routing
- https://developers.cloudflare.com/ai-gateway/
- https://lmsys.org/blog/2024-07-01-routellm/
- https://arxiv.org/html/2502.03771v5
- https://www.elastic.co/search-labs/blog/improving-information-retrieval-elastic-stack-hybrid
- https://trychroma.com/research/evaluating-chunking
- https://arxiv.org/html/2410.13070v1
- https://www.trychroma.com/research/context-rot
- https://arxiv.org/abs/1603.09320
- https://www.microsoft.com/en-us/research/publication/diskann-fast-accurate-billion-point-nearest-neighbor-search-on-a-single-node/
- https://qdrant.tech/articles/vector-search-filtering/
- https://huggingface.co/blog/embedding-quantization
- https://cursor.com/blog/secure-codebase-indexing
- https://www.anthropic.com/research/building-effective-agents
- https://www.anthropic.com/engineering/multi-agent-research-system
- https://www.anthropic.com/engineering/writing-tools-for-agents
- https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- https://modelcontextprotocol.io/specification/latest
- https://temporal.io/blog/durable-execution-means-deciding-what-survives-failure
- https://docs.langchain.com/oss/python/langgraph/persistence
- https://www.anthropic.com/engineering/claude-code-sandboxing
- https://modal.com/resources/best-microvm-sandboxes-ai-code-execution
- https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/
- https://ai.meta.com/blog/practical-ai-agent-security/
- https://arxiv.org/abs/2506.08837
- https://arxiv.org/abs/2503.18813
- https://arxiv.org/abs/2306.05685
- https://hamel.dev/blog/posts/evals-faq/
- https://www.anthropic.com/engineering/a-postmortem-of-three-recent-issues
- https://developers.google.com/machine-learning/guides/rules-of-ml
- https://docs.feast.dev/getting-started/concepts/point-in-time-joins
- https://docs.cloud.google.com/architecture/implement-two-tower-retrieval-large-scale-candidate-generation
- https://arxiv.org/abs/2006.11632
