---
name: arch-condense-adr
description: Load when an accepted architecture decision record (ADR) of pim-agent must be condensed into `.opencode/skills/arch-load/references/architecture.md` and the `AGENTS.md` rules. Input is the ADR file name.
---

# Condense an accepted ADR

Paths are relative to `.opencode/skills/arch-load/`. Only the `architect` agent runs this skill.

**Input:** one ADR file name in `references/adr/`, for example `0007-deployment-neutral-workers.md`. If it is missing or ambiguous, ask the user.

## Hard rule

The ADR's `Status` MUST be exactly `Accepted`. For any other status (`Proposed`, `Deprecated`, `Superseded by ADR-NNNN`) stop, change no file and tell the user the current status. Never set the status yourself; only the maintainer accepts an ADR.

## Steps

1. Read the ADR, every ADR it supersedes, and `references/architecture.md`.
2. Write the decision into the matching arc42 section of `references/architecture.md` with every detail needed to implement it (formats, names, limits, defaults). Replace content that the ADR changes or that came from a superseded ADR; leave no contradicting statement.
3. Remove the mark *(proposed)* from all content this ADR decides. Never add *(proposed)*: only accepted decisions are condensed.
4. Apply every rule listed under `Affects rules` and every new rule the decision implies: architecture rules in sections 4.4 and 7.2 of `references/architecture.md`, general rules in `AGENTS.md`, code-style rules in the area `AGENTS.md` files. Keep existing rule IDs; give a new rule the next free number of its prefix; do not reuse the ID of a removed rule.
5. Update or remove the entry in section 8 (risks and open points) that the ADR resolves.
6. If a section number changes, update the references to it in `AGENTS.md`, the area `AGENTS.md` files and the skills in `.opencode/skills/`.
7. Do not link or name ADRs in `architecture.md`, `AGENTS.md`, area `AGENTS.md` files or skills. Leave out reasons, rejected options and history; they stay in the ADR.
8. Do not change the ADR itself.
