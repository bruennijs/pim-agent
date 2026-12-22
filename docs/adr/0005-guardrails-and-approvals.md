# 0005 – Guardrails and approvals through workflow Updates

- Status: Proposed
- Date: 2026-12-22
- Affects rules: SEC-01 to SEC-04, WF-05

## Context

The assistant may act on the real mailbox and calendar. Wrong actions (a sent mail, a declined meeting, a deleted mail) cannot be undone. The user wants to see and decide in a low-threshold UI without third-party services.

## Decision

**Allowed without approval:** read, classify, flag, move into configured folders, create drafts.

**Only after approval:** send mail, delete mail, RSVP (accept, decline, tentative), create or change calendar entries.

Mechanism:

- Activities and agents return risky actions as `ProposedAction` with `action_id`, `type`, `payload`, `reason`.
- The workflow keeps the list of open proposals, sets search attribute `NeedsApproval = true` and updates its current details.
- Query `pending_approvals` returns open proposals.
- Update `decide` with `Decision {action_id, decision: approve | reject, comment?}`; a validator rejects unknown or already decided IDs.
- Missing decision after a timeout (default 7 days) counts as `reject`.
- Only approved actions are executed, each as its own activity with the decision in its input.

UI stages:

- Stage 0: Temporal Web UI (Update dialog, Queries tab). Terminate and reset disabled in the UI; signals and updates stay enabled.
- Stage 1: own small page in `workers/hitl` using the Temporal client (list workflows with `NeedsApproval = true`, query, update).
- Later: notifications (ntfy, Matrix or Telegram) – own ADR.

## Consequences

- Positive: every risky action is visible, decided and recorded in the workflow history.
- Negative: the Web UI has no forms; JSON input is needed in stage 0.
- Follow-up: tests per action type that prove no execution without approval.
