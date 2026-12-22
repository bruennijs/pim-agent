---
name: new-capability
description: Add a new capability to pim-agent (contract, manifest, implementation, tests). Use when a workflow needs a new unit of work such as mail.classify or calendar.find_conflicts.
---

# New capability

Read first: `AGENTS.md`, `docs/adr/0004-capabilities-with-replaceable-implementations.md`, `contracts/AGENTS.md`, `capabilities/AGENTS.md`.

1. **Name** it `<domain>.<verb>[_<object>]`. Check `capabilities/` that it does not exist yet.
2. **Contract:** add input and output models in `contracts/src/pim_contracts/<domain>.py`. Export JSON Schemas.
3. **Choose the implementation** in this order and stop at the first that works: `rule` → `script` → `service` → `llm-agent`. Use `cascade` when a rule covers most cases.
4. **Manifest:** create `capabilities/<name>.yaml` (input, output, implementation, task queue, timeouts, `proposes:` for risky actions).
5. **Implement:**
   - `rule` or activity code: in the matching worker under `workers/`
   - `script`: in `workers/scripts/`, following the script contract
   - `llm-agent`: use the `add-llm-agent` skill
6. **Register** the capability in the capability client in `workflows/`.
7. **Tests:** unit tests for the implementation; idempotency test; for risky actions a test that nothing runs without approval.
8. Run `make check`. Update `docs/architecture/architecture.md` section 4.3 if the capability is part of a use case.
