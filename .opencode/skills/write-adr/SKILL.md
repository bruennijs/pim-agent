---
name: write-adr
description: Write a new Architecture Decision Record for pim-agent and update the rules it affects. Use when a rule in AGENTS.md changes, a technology is chosen, or an architecture question is decided.
---

# Write an ADR

1. Copy `docs/adr/0000-template.md` to `docs/adr/NNNN-<short-title>.md` with the next free number.
2. Fill in context, decision (phrased as rules an agent can follow), options and consequences. Status `Proposed`.
3. List the affected rule IDs (for example `WF-03`, `SEC-01`).
4. Update the affected rules in `AGENTS.md` or the area `AGENTS.md` in the same change, with a link to the ADR.
5. Add the ADR to the table in `docs/adr/README.md` and, if relevant, to section 3 of `docs/architecture/architecture.md`.
6. Never edit the decision of an accepted ADR. Write a new ADR and set the old one to `Superseded by ADR-NNNN`.
7. The maintainer sets the status to `Accepted`.
