---
name: arch-write-adr
description: Load when writing, superseding or changing the status of an architecture decision record (ADR) of pim-agent in `.opencode/skills/arch-load/references/adr/`.
---

# Workflow

ADRs live in `.opencode/skills/arch-load/references/adr/`; the paths `references/adr/…` below are relative to `.opencode/skills/arch-load/`. Only the `architect` agent writes these files.

1. Copy the [template](./references/0000-template.md) of this skill to `references/adr/NNNN-<short-title>.md` with the next free number.
2. Fill in context, decision (phrased as rules an implementing agent can follow), options and consequences. Status `Proposed`.
3. If you can not fill any reasonable content taken from the prompt ask user for details for all open chapters/sections.
4. List the affected rule IDs (for example `WF-03`, `SEC-01`).
5. Add the ADR to the table in `references/adr/README.md`.
6. Never edit the decision of an accepted ADR. Write a new ADR and set the old one to `Superseded by ADR-NNNN`.
7. Only the maintainer sets the status to `Accepted`.
