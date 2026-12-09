# System Design Primer: a Claude skill

A [Claude Code](https://claude.com/claude-code) skill that turns Donne Martin's
[System Design Primer](https://github.com/donnemartin/system-design-primer) into a
working method for designing large-scale systems and preparing for system design
and object-oriented design interviews.

## What it does

When you ask Claude to design a scalable service, explain a trade-off (CAP, SQL vs
NoSQL, caching, sharding, queues, REST vs RPC), do back-of-the-envelope capacity
math, review a scaling bottleneck, practice object-oriented design, or run a mock
interview, the skill gives it:

- a 4-step framework (use cases and constraints, high-level design, core components, scale it) with a symptom-to-remedy scaling playbook
- trade-offs and disadvantages for every component
- the primer's numbers (powers of two, latency table, availability math, usage calculations)
- condensed worked solutions for all 8 system design cases and 6 object-oriented design cases
- an interview study plan, a mock-interview procedure and the primer's reading lists
- explicit labelling of what comes from the primer and what is general knowledge

## Layout

```
system-design-primer/
  SKILL.md                    entry point: modes, framework, playbook, decision rules
  references/
    concepts.md               every topic in the primer's index, with pros and cons
    estimation.md             numbers, formulas and the usage math from each solution
    case-studies.md           the 8 system design solutions condensed
    ood.md                    the 6 OOD solutions, with known bugs in the primer's code
    study-plan.md             study tracks, mock interview, extra questions, resources
```

## Install

Copy the folder into your personal skills directory:

```bash
git clone https://github.com/arunkuttiyani/system-design-primer-skill.git
cp -R system-design-primer-skill/system-design-primer ~/.claude/skills/
```

Or put it in a project's `.claude/skills/` to scope it to that project. Claude Code
picks up new skills at the start of a session.

## Testing notes

The skill was smoke-tested with fresh subagents. It triggered and was followed for
system design, concept, estimation, object-oriented design, mock-interview and
study-plan prompts, and stayed out of the way for an unrelated coding prompt. A
scaling-review prompt ("our single VM is slow at peak") did not trigger it, so name
the skill explicitly in that case.

## Attribution and license

The content is an adapted summary of the
[System Design Primer](https://github.com/donnemartin/system-design-primer) by
Donne Martin, licensed under
[Creative Commons Attribution 4.0 International](http://creativecommons.org/licenses/by/4.0/).
See [LICENSE](LICENSE). Changes: condensed and reorganized into a skill, with added
notes on dated material and known bugs in the original code samples.
