# AGENTS.md – workers/

Activity workers. Each subfolder is one worker process and one package: `imap`, `smtp`, `caldav`, `scripts`, `hitl`, …

## Rules

- **ACT-01 (MUST)** Activities are idempotent. Derive the idempotency key from `activity.info().workflow_id` and `activity.info().activity_id`; check before you change state (for example, an IMAP keyword marks a processed step).
- **ACT-02 (MUST)** Set a start-to-close timeout for every activity. Activities that can run longer than 30 s heartbeat and have a heartbeat timeout.
- **ACT-03 (MUST)** One versioned task queue per worker or capability group: `<domain>-<worker>.v<major>`, for example `mail-imap.v1`.
- **ACT-04 (MUST)** Business outcomes are `TaskResult.outcome`; technical errors raise exceptions. Invalid input raises `ApplicationError(non_retryable=True)`.
- **ACT-05 (MUST)** Risky actions (send, delete, RSVP, calendar write) run only in activities whose input contains an approved `Decision`; they reject input without it.
- **ACT-06 (MUST)** No personal data in logs (SEC-02). Log IDs and counts.
- **ACT-07 (MUST)** Credentials come from environment variables; never from files in the repo.
- **ACT-08 (SHOULD)** Keep protocol code (IMAP, CalDAV) behind a small port interface so that tests use fakes.
- **ACT-09 (MUST)** `workers/scripts` runs scripts with the script contract from [ADR-0004](../docs/adr/0004-capabilities-with-replaceable-implementations.md): JSON stdin/stdout, exit codes 0, 2, 75, other.

## Worker layout (planned)

```text
workers/<name>/
├── pyproject.toml
├── src/pim_worker_<name>/
│   ├── activities.py
│   ├── ports.py
│   └── main.py          # Worker(task_queue=..., activities=[...])
└── tests/
```
