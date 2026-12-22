# 0001 – Temporal as orchestrator

- Status: Accepted
- Date: 2026-12-22
- Affects rules: WF-01 to WF-05, ACT-01 to ACT-04

## Context

Each mail goes through several steps: classify, extract, plan, wait for a human, act. Some steps call LLMs and take minutes; approvals can take days. We need durable state, retries, timeouts, visibility per mail and a way for a human to send a decision into a running process. The engine must be open source with an OSI-approved license and run locally and in the cloud. Evaluation: [research/architecture-evaluation.md](../../research/architecture-evaluation.md) (German).

## Decision

We use **Temporal** (MIT) as the only orchestrator.

- One workflow execution per mail; workflows coordinate, activities do the work.
- Workers connect to task queues; local workers (browser, HITL) and cloud workers use the same server.
- Human decisions enter workflows through Updates (with validators); state is read through Queries.
- The Temporal Web UI is the first user interface for status and approvals.
- No comparison spike with other engines.

## Options considered

1. **Temporal** – mature, MIT, Python SDK, Web UI, signals/updates/queries, schedules. No built-in trigger connectors.
2. Conductor OSS (Apache-2.0) – JSON workflow definitions, UI; human tasks only via API.
3. Hatchet (MIT) – younger, smaller community.
4. n8n, Restate, Inngest, Windmill – excluded by license (SUL, BUSL, SSPL, AGPL/commercial parts).

## Consequences

- Positive: durable execution, replay, built-in UI, one model for automation and HITL.
- Negative: workflow code must be deterministic and replay-safe; triggers (new mail) are our code (schedule + poll workflow, later IMAP IDLE with Signal-With-Start).
- Follow-up: replay tests in CI; payload codec and codec server; search attributes registered in every environment.
