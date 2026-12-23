---
name: arch-load
description: Load arc42 document(s) and ADRs when writing a feature roadmap, feature specification or plan, assess general macro or system architecture or changing the architecture.
---

# Architecture

The architecture of pim-agent and its decision log live in this skill folder.

| File | Content |
|---|---|
| `references/architecture.md` | Condensed, binding target architecture (arc42): goals, context, building blocks, rules (sections 4.4 and 7.2), runtime, deployment |
| `references/adr/` | Architecture decision records (decision log of the maintainer); index in `references/adr/README.md` |

## Use

1. Read `references/architecture.md` before you write a spec or assess the macro or system architecture.
2. Read ADRs in `references/adr/` only when you need the reasons or rejected options behind a decision.
3. Do not change these files unless you are the `architect` agent. Propose architecture violations or rule changes to the user (GEN-02).
