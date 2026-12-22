---
name: new-workflow
description: Add or change a Temporal workflow in pim-agent (deterministic code, approvals, Web UI status, replay tests). Use for any change in workflows/.
---

# New or changed workflow

Read first: `AGENTS.md`, `workflows/AGENTS.md`, `docs/adr/0001-temporal-as-orchestrator.md`, `docs/adr/0005-guardrails-and-approvals.md`, architecture sections 4.2 and 5.

1. **Contracts:** one input and one output model in `pim_contracts`.
2. **Workflow ID:** define the stable business key (WF-02).
3. **Steps:** call only capabilities through the capability client (WF-04). No I/O in workflow code (WF-01).
4. **Status:** set `static_summary` at start; call `workflow.set_current_details` at each step; set search attributes without personal data.
5. **Approvals:** for risky actions add Query `pending_approvals`, Update `decide` with validator, `workflow.wait_condition` with timeout (default reject).
6. **Changing a released workflow:** use `workflow.patched("<change-id>")` or a new workflow type; never reorder or remove existing commands without a patch.
7. **Register** the workflow in the workflow worker.
8. **Tests:** time-skipping test environment with mocked activities; approve, reject and timeout paths; replay test with a stored history in `workflows/tests/histories/`.
9. Run `make check`; update the architecture document section 4.2.
