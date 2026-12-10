# System design: a skill for Claude Code

**In one sentence:** this skill helps Claude design large-scale software and AI systems, review existing ones, and coach you for system design interviews, using current practice (last reviewed December 2026).

It started from the well-known open-source [System Design Primer](https://github.com/donnemartin/system-design-primer) by Donne Martin and keeps its central idea: **everything is a trade-off**. The primer dates from about 2017, so the material has been rewritten and extended with newer sources.

## What is a Claude skill?

A skill is a folder of instructions and reference notes that Claude Code loads on its own when your request matches the skill's description. You do not have to run a command. You ask a question, and Claude pulls in the skill when it is relevant.

## Why use this one?

- **One consistent method** for designs and reviews, with the downside of every choice.
- **Current material:** AI systems, reliability, security, event-driven design, distributed databases and cost, which the original covered thinly or not at all.
- **Dated facts:** versions, prices and limits carry an "as of" date and a source link.
- **Honest labels:** claims that rest on weak sources are marked "(unverified)" or left out.

## What can you ask it?

| You ask something like... | What Claude does |
|---|---|
| "Design a ride-hailing app for 10 million users" | Scopes it, estimates, designs, digs into the hard parts, then covers failure, security and cost. |
| "Design a RAG chatbot over our company documents" | Adds retrieval, permissions, token and GPU sizing, evaluation and prompt-injection defences. |
| "Our single server is slow at peak. What should we change first?" | Says what to measure, then orders fixes by payoff. |
| "Queue or event log for order processing?" | Compares them and says what each one costs. |
| "300M requests a month at 20:1 reads to writes. Writes per second?" | Does the math and shows the assumptions. |
| "Help me practise designing a parking lot in Python" | Walks through the design with runnable, typed code. |
| "Run a mock system design interview" | Plays the interviewer, probes, then scores you. |
| "I have two weeks before an interview" | Builds a plan for your level and timeline. |

## What is inside

```
system-design-primer/
  SKILL.md                       Entry point: modes, method, scaling playbook, decision rules
  references/
    concepts.md                  Core fundamentals
    data.md                      Databases, consistency, replication, sharding, search, vectors
    messaging.md                 Queues, logs, sagas, workflows, streaming, live updates
    networking-caching-apis.md   Caching, CDN, load balancing, protocols, APIs, rate limiting
    reliability.md               SLOs, overload, multi-region, deploys, observability, outages
    architecture.md              Monolith vs services, compute, scaling stages, cost
    security.md                  Threat modeling, identity, encryption, privacy, LLM security
    ai-systems.md                LLM serving, RAG, agents, evaluation, recommendations
    building-blocks.md           Hashing, consensus, IDs, CRDTs, probabilistic structures
    estimation.md                Latency, throughput, limits, cost and worked examples
    case-studies.md              Worked designs
    real-world.md                How real companies build now
    ood.md                       Low-level design exercises with tested Python
    study-plan.md                Interview rounds, study plans, mock rubric, question bank
    freshness.md                 What expires and how to re-check it
```

Claude reads `SKILL.md` first and opens only the reference files a question needs.

## Install

```bash
git clone https://github.com/arunkuttiyani/system-design-primer-skill.git
cp -R system-design-primer-skill/system-design-primer ~/.claude/skills/
```

To update an existing copy, delete `~/.claude/skills/system-design-primer` and copy again. To use it in one project only, copy it to that project's `.claude/skills/` folder instead. Start a new Claude Code session afterwards.

To check that it works, ask: "Design a Pastebin for 10 million users."

## How well does it work?

In December 2026 I ran fresh Claude sessions on prompts that never mentioned the skill:

| Prompt | Result |
|---|---|
| A chatbot over 2 million internal documents with restricted access | Triggered; read the AI, security, estimation and case study files |
| One server running the app and database, slow at 9am | Triggered; said to measure first, then ordered the fixes |
| A food delivery order flow that must never double charge | Triggered; used holds before capture, idempotency keys, an outbox and reconciliation |

The code samples in `ood.md` were also run on Python 3.12. Each prompt was run once, so treat this as a smoke test and not a guarantee.

## How it was built, and its limits

Research agents gathered material from official documentation, engineering blogs, papers and standards bodies, and writer agents turned it into the reference files. This is AI-assisted work:

- No human expert has reviewed it line by line. Check anything important at the linked source.
- Some sources could only be read in part, and some claims are secondary. Look for "(unverified)".
- Fast-moving areas such as AI tooling, prices and cloud limits will go out of date first. `freshness.md` explains how to re-check them.

## Attribution and license

Adapted from the [System Design Primer](https://github.com/donnemartin/system-design-primer) by Donne Martin and extended, under [Creative Commons Attribution 4.0 International](http://creativecommons.org/licenses/by/4.0/). See [LICENSE](LICENSE) for the changes made.
