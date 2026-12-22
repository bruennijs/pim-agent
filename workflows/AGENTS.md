# AGENTS.md – workflows/

Temporal workflow code (package `pim_workflows`): the coordinator. Read [ADR-0001](../docs/adr/0001-temporal-as-orchestrator.md) and [docs/architecture/architecture.md](../docs/architecture/architecture.md) sections 4.2 and 5 first.

## Rules

- **WF-01 (MUST)** Deterministic code only. Forbidden in workflow code: I/O, network, file access, `datetime.now()`, `random`, `uuid.uuid4()`, threads, environment variables, logging with the standard logger. Use `workflow.now()`, `workflow.uuid4()`, `workflow.random()`, `workflow.sleep()`, `workflow.logger`.
- **WF-02 (MUST)** Workflow ID for mail processing: `mail-<sha256 of Message-ID, first 32 hex chars>`. Other workflows: `<type>-<stable business key>`.
- **WF-03 (MUST)** Changes to released workflows are replay-safe: use `workflow.patched()` or a new workflow type. Every workflow has a replay test against stored histories in `tests/histories/`.
- **WF-04 (MUST)** Call work only through the capability client (`pim_workflows.capabilities`). No direct imports from `workers/` or `agents/`.
- **WF-05 (MUST)** Set `static_summary` at start and update current details (`workflow.set_current_details`) at each step. Text contains only IDs, categories and step names – no personal data.
- **WF-06 (MUST)** Risky actions follow [ADR-0005](../docs/adr/0005-guardrails-and-approvals.md): collect `ProposedAction`s, expose Query `pending_approvals`, accept Update `decide` with a validator, wait with `workflow.wait_condition` and a timeout.
- **WF-07 (MUST)** Import contracts with `workflow.unsafe.imports_passed_through()`.
- **WF-08 (SHOULD)** Long-lived workflows (pollers, follow-ups) use `continue_as_new` before the history grows large.
- **WF-09 (SHOULD)** One child workflow per sub-process with its own lifecycle (for example invitations).

## Tests

- Workflow tests use the Temporal time-skipping test environment and mocked activities.
- Every approval path has a test: approve, reject, timeout.
