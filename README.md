# System Design Primer: a skill for Claude Code

**In one sentence:** this skill teaches Claude to design large-scale systems, and to coach you for system design interviews, the way the well-known open-source [System Design Primer](https://github.com/donnemartin/system-design-primer) teaches it.

## What is a Claude skill?

A skill is a folder of instructions and reference notes that Claude Code loads on its own when your request matches the skill's description. You do not have to run a command. You just ask a question, and Claude pulls in the skill when it is relevant.

## Why use this one?

Without it, Claude answers system design questions from general knowledge, and the structure and depth vary from answer to answer. With it, Claude follows one consistent method, uses the primer's numbers and worked examples, and always tells you the downsides of each choice. It also says clearly which parts come from the primer and which are its own general knowledge.

## What can you ask it?

| You ask something like... | What Claude does |
|---|---|
| "Design a URL shortener / Twitter feed / web crawler / ride-hailing app for 10 million users" | Walks through four steps: requirements and numbers, high-level design, core components, then how to scale. It states the trade-off of every component. |
| "When should I use write-behind instead of cache-aside?" | Explains the concept with advantages, disadvantages and when to use each, taken from the primer's notes. |
| "We get 300M requests a month at 20:1 reads to writes. How many writes per second? How much downtime does 99.99% allow?" | Does the back-of-the-envelope math with the primer's shortcuts and tables. |
| "Our single server is slow at peak. What should we change first?" | Applies a symptom-to-fix playbook and orders the work. (See the note on triggering below.) |
| "Help me practice designing a parking lot in Python" | Walks through the class design and writes corrected, runnable code. |
| "Run a mock system design interview with me" | Plays the interviewer, gives a one-line prompt, probes your answer, then grades you. |
| "I have two weeks before an interview. What should I study?" | Builds a study plan for your timeline and experience level. |

## What is inside

```
system-design-primer/
  SKILL.md                  The entry point. Picks a mode, holds the 4-step framework,
                            the scaling playbook and quick decision rules.
  references/
    concepts.md             Every topic in the primer (CAP, caching, sharding, queues,
                            REST vs RPC ...) with pros, cons and when to use each.
    estimation.md           Powers of two, latency numbers, availability math and the
                            usage calculations from every solution.
    case-studies.md         The 8 system design solutions, condensed.
    ood.md                  The 6 object-oriented design solutions, plus bugs found in
                            the original code samples.
    study-plan.md           Study tracks by timeline, mock interview steps, extra practice
                            questions and reading lists.
```

Claude reads `SKILL.md` first and opens the reference files only when a question needs that detail. This keeps answers fast while still letting it go deep.

## Install

Copy the skill folder into your personal skills directory so it is available in every project:

```bash
git clone https://github.com/arunkuttiyani/system-design-primer-skill.git
cp -R system-design-primer-skill/system-design-primer ~/.claude/skills/
```

To use it in one project only, copy it to that project's `.claude/skills/` folder instead. Start a new Claude Code session afterwards, because skills are discovered at session start.

To check that it works, ask: "Design a Pastebin for 10 million users." Claude should show a step-by-step design with trade-offs and mention the System Design Primer.

## How well does it work?

I tested it with fresh Claude sessions on prompts that never mentioned the skill:

- It triggered and was followed for system design, concept, estimation, object-oriented design, mock interview and study plan prompts.
- It stayed out of the way on an unrelated coding question.
- It did **not** trigger when a prompt described a slow single server without any design wording. Ask for it by name in that case ("use the system-design-primer skill").

Each prompt was run once, so treat this as a smoke test and not a guarantee.

## Good to know

- The primer dates from about 2017. Principles still hold, but some tool details are old (for example the MySQL query cache was removed in MySQL 8.0, and "master/slave" is now usually "primary/replica").
- The primer lists consistent hashing, scatter-gather and MapReduce as "under development". Where the skill covers them, it says the detail is general knowledge.
- Some of the primer's code samples contain bugs. `ood.md` lists them so Claude does not copy them.

## Attribution and license

The content is an adapted summary of the [System Design Primer](https://github.com/donnemartin/system-design-primer) by Donne Martin, licensed under [Creative Commons Attribution 4.0 International](http://creativecommons.org/licenses/by/4.0/). See [LICENSE](LICENSE). Changes: condensed and reorganized into a skill, with added notes on dated material and on bugs in the original code samples.
