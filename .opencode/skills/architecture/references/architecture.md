# Architecture – pim-agent

Lean [arc42](https://arc42.org). This document is the **condensed, binding target architecture** for implementation. It is derived from the architecture decisions kept by the maintainer; every accepted decision changes this document in the same change. Do not look for further architecture sources. Items marked *(proposed)* are not yet decided; implement them as described, but expect changes.

Architecture rules are in section 4.4 (building blocks) and section 7.2 (security and guardrails). Rules are written as `ID (level)` rule – *check*; **MUST** is binding, **SHOULD** may be broken only with a written reason in the change. Only a few code-style rules stay in the area `AGENTS.md` files.

## 1. Goals and constraints

**Goals**

- Process each incoming mail automatically: classify, prioritise, file, extract data, propose replies and calendar actions.
- Make every step visible: status per mail, inputs, outputs and decisions.
- Keep the human in control of every risky action.
- Learn and experiment with workflow engines and AI agents in an open-source way.

**Constraints**

- Mail and calendar provider: mailbox.org (IMAP, SMTP, CalDAV, CardDAV, Sieve).
- Only OSI-approved licenses.
- No third-party SaaS that sees mail content.
- Every worker, including the workflow worker (coordinator), runs as a plain Python process – locally or in the cloud. The same code can be packaged as a container and deployed with Helm *(proposed)*. Workers that need the local machine (browser, human in the loop) run there.
- Everything in the repository is written in English.

## 2. Context

```text
            +-------------------+
  Human --> |  Temporal Web UI  |  status, approvals (Update "decide")
            |  later: hitl page |
            +---------+---------+
                      |
              +-------v--------+         +------------------+
              | Temporal server| <-----> | Workflow worker  |  coordinator
              +-------+--------+         +------------------+
                      | task queues
     +----------------+-----------------+------------------+
     |                |                 |                  |
+----v-----+   +------v-----+   +-------v------+   +-------v------+
| imap/smtp|   |  caldav /  |   |    later:    |   |  LLM agents  |
|  worker  |   |  carddav   |   |   services   |   |  (opencode,  |
+----+-----+   +------+-----+   +--------------+   |  pydantic-ai)|
     |                |                            +--------------+
     v                v
  mailbox.org     mailbox.org
```

## 3. Solution strategy

| Topic | Decision |
|---|---|
| Orchestration | Temporal is the only orchestrator. One workflow execution per mail. Workflows coordinate, activities do the work. Human decisions enter through Updates, state is read through Queries. |
| Language | Python with the Temporal Python SDK for workflows and workers. Other languages for later services and scripts only after a separate decision. |
| Contracts | Pydantic v2 models, `temporalio.contrib.pydantic.pydantic_data_converter` *(proposed)* |
| Safety | Guardrails; approvals through the workflow Update `decide` *(proposed)* |
| Tooling | `uv` workspace, `ruff`, `pyright` or `mypy` (strict), `pytest`, `make check` *(proposed)* |

Rejected: other engines (Conductor OSS, Hatchet) and engines with non-OSI licenses (n8n, Restate, Inngest). Do not introduce a second orchestrator.

## 4. Building blocks

### 4.1 Monorepo

```text
pim-agent/
├── AGENTS.md
├── pyproject.toml            # uv workspace root
├── contracts/                # package pim_contracts
├── workflows/                # package pim_workflows (coordinator)
├── workers/
│   ├── imap/                 # read, flag, move, append drafts
│   ├── smtp/                 # send (only after approval)
│   ├── caldav/               # calendar and contacts
│   └── hitl/                 # later: small approval page
├── agents/                   # LLM agent definitions
├── deploy/                   # compose, minikube, helm
└── docs/architecture/
```

### 4.2 Workflows

- `MailWorkflow` – one execution per mail (ID `mail-<hash of Message-ID>`). Steps: fetch metadata → classify (1.1) → prioritise (1.2) → extract (5.1, 5.2) → plan actions → wait for approvals → execute approved actions → file (1.3).
- `InvitationWorkflow` – child workflow for ICS invitations (4.1): check conflicts, propose RSVP, wait for approval, send iMIP reply.
- `FollowUpWorkflow` – started by a schedule (3.3): compare sent mails with replies, create follow-up drafts.
- `MailboxPollWorkflow` – started by a Temporal Schedule; lists new mails and starts `MailWorkflow` per mail. Duplicate starts are rejected by the workflow ID.

### 4.3 Contracts *(proposed)*

All shared types live in `contracts/` (package `pim_contracts`).

- `TaskInput` – `schema_version`, `input`, `context_refs`, `policy`, `idempotency_key`
- `TaskResult` – `outcome` (`done`, `not_applicable`, `needs_approval`), `output`, `proposed_actions`, `confidence`, `reasons`
- `ProposedAction` – `action_id`, `type` (`send`, `delete`, `rsvp`, `calendar_create`, `calendar_update`), `payload`, `reason`
- `Decision` – `action_id`, `decision` (`approve`, `reject`), optional `comment`
- Domain types: `MailRef` (account, folder, UID, UIDVALIDITY), `MailMetadata`, `Classification`, `Invoice`, `Order`, `Invitation`, `CalendarEvent`
- Technical failures are exceptions (`ApplicationError`, `non_retryable=True` for invalid input), not result values.
- JSON Schemas are exported from the models for non-Python implementations.

### 4.4 Rules

**Contracts**

- **CON-01 (MUST)** Change contracts before the code that uses them; contract changes and their users go into the same change. – *review*
- **CON-02 (MUST)** One input model and one output model per workflow, activity and Update. – *review*
- **CON-03 (MUST)** Additive changes keep `schema_version`. Breaking changes (rename, remove, type change, new required field) bump `schema_version`; keep the old model while running workflows may use it. – *review, replay test*
- **CON-04 (MUST)** No mail bodies or attachments in models passed through Temporal (2 MB payload limit, privacy); pass `MailRef` and load the data in the activity. – *review*
- **CON-05 (MUST)** Models are pure data: no I/O, no imports from `workflows/`, `workers/` or `agents/`. They must be importable inside the Temporal workflow sandbox. – *import lint*
- **CON-07 (MUST)** Exported JSON Schemas are regenerated with every contract change. – *CI check*

**Workflows**

- **WF-01 (MUST)** Deterministic code only. Forbidden in workflow code: I/O, network, file access, `datetime.now()`, `random`, `uuid.uuid4()`, threads, environment variables, logging with the standard logger. Use `workflow.now()`, `workflow.uuid4()`, `workflow.random()`, `workflow.sleep()`, `workflow.logger`. – *Temporal sandbox, replay test*
- **WF-02 (MUST)** Workflow ID for mail processing: `mail-<sha256 of Message-ID, first 32 hex chars>`. Other workflows: `<type>-<stable business key>`. – *unit test*
- **WF-03 (MUST)** Changes to released workflows are replay-safe: use `workflow.patched()` or a new workflow type. Every workflow has a replay test against stored histories in `tests/histories/`. – *replay test*
- **WF-04 (MUST)** Workflows call work only as activities (`workflow.execute_activity` with activity name and task queue). No direct imports from `workers/` or `agents/`. – *import lint*
- **WF-05 (MUST)** Set `static_summary` at start and update current details (`workflow.set_current_details`) at each step. Text contains only IDs, categories and step names (SEC-02). – *workflow test*
- **WF-06 (MUST)** Risky actions follow section 5.2: collect `ProposedAction`s, expose Query `pending_approvals`, accept Update `decide` with a validator, wait with `workflow.wait_condition` and a timeout. – *workflow tests: approve, reject, timeout*
- **WF-08 (SHOULD)** Long-lived workflows (pollers, follow-ups) use `continue_as_new` before the history grows large.
- **WF-09 (SHOULD)** One child workflow per sub-process with its own lifecycle (for example invitations).

**Workers**

- **ACT-01 (MUST)** Activities are idempotent. Derive the idempotency key from `activity.info().workflow_id` and `activity.info().activity_id`; check before you change state (for example, an IMAP keyword marks a processed step). – *test*
- **ACT-02 (MUST)** Set a start-to-close timeout for every activity. Activities that can run longer than 30 s heartbeat and have a heartbeat timeout. – *review*
- **ACT-03 (MUST)** One versioned task queue per worker: `<domain>-<worker>.v<major>`, for example `mail-imap.v1`. – *review*
- **ACT-04 (MUST)** Business outcomes are `TaskResult.outcome`; technical errors raise exceptions. Invalid input raises `ApplicationError(non_retryable=True)`. – *test*
- **ACT-06 (SHOULD)** Keep protocol code (IMAP, CalDAV) behind a small port interface so that tests use fakes.

**LLM agents**

- **AG-01 (MUST)** An agent is called by an activity in a worker and never talks to Temporal, the mailbox or the calendar on its own. It returns a `TaskResult` with `confidence`, `reasons` and `proposed_actions` and never performs a risky action (SEC-01). – *review, agent test cases*
- **AG-02 (MUST)** Everything that defines an agent is a file in `agents/<name>/` and versioned. – *review*
- **AG-03 (SHOULD)** Every agent has test cases in `agents/<name>/cases/` that run in CI without network (recorded or fake model).
- **AG-04 (MUST)** Use an agent only when rules or code cannot solve the task. Document in the agent's `README.md` why. – *review*
- **AG-06 (SHOULD)** Agent output is validated against the output contract; invalid output is a retryable failure at most twice, then `needs_approval`.

## 5. Runtime view

### 5.1 New mail

1. `MailboxPollWorkflow` (schedule, every few minutes) runs the activity `list_new_mails`.
2. For each new mail it starts `MailWorkflow` with ID `mail-<hash>`; an existing ID means already processed.
3. `MailWorkflow` runs its steps as activities and sets its current details for the Web UI.
4. Allowed actions run directly; risky actions become `ProposedAction`s (see 5.2).
5. The workflow waits on `workflow.wait_condition` until every proposal has a `Decision`, or the timeout expires.
6. Approved actions run as activities; the workflow ends with a summary.

Later option: an IMAP IDLE listener that uses Signal-With-Start instead of polling.

### 5.2 Approval *(proposed)*

- Which actions need approval: SEC-01 and SEC-03 (section 7.2).
- The workflow keeps the open proposals, sets search attribute `NeedsApproval = true` and updates its current details.
- Query `pending_approvals` returns open proposals.
- Update `decide` takes `Decision` (`{"action_id": "...", "decision": "approve" | "reject"}`); a validator rejects unknown or already decided IDs.
- No decision within 7 days counts as `reject`.
- Each approved action runs as its own activity with the `Decision` in its input (ACT-05).
- Stage 0: Temporal Web UI (Update dialog, Queries tab). Stage 1: own page in `workers/hitl` that lists workflows with `NeedsApproval = true`. Later: notifications (ntfy, Matrix or Telegram).

## 6. Deployment

### 6.1 Worker processes *(proposed)*

- Every worker, including the workflow worker, starts with one command: `python -m <package>` (for example `python -m pim_workflows`, `python -m pim_worker_imap`).
- All configuration comes from environment variables: Temporal address, namespace, TLS files, task queue, credentials. No environment-specific config files, no hard-coded hosts.
- Workers keep no local state; they can be restarted and scaled to several replicas at any time.
- Workers shut down cleanly on SIGTERM.
- Where a worker runs is a deployment choice; the code does not change. Each worker can be built into a container image; `deploy/` holds Compose files and Helm charts, added when needed.

### 6.2 Stages

| Stage | Setup |
|---|---|
| 0 – local | `temporal server start-dev` (SQLite), all workers as local Python processes |
| 1 – containers | Temporal (Helm) with PostgreSQL in minikube; workers as container images with Helm deployments |
| 2 – distributed | Temporal and the workflow worker in the cloud (process or container); local workers (browser, HITL) on the local machine connect via mTLS |

## 7. Cross-cutting concepts

### 7.1 Concepts

- **Visibility:** static summary and current details per workflow, activity summaries, 2–3 search attributes without personal data (for example `Category`, `NeedsApproval`, `UseCase`).
- **Privacy:** payload codec encrypts all payloads; a local codec server decodes them for the Web UI.
- **Write protection in the UI:** terminate and reset disabled; signals and updates stay enabled for approvals.
- **Secrets:** app passwords from 1Password via environment variables.
- **Observability:** structured logs without personal data; Temporal metrics.
- **Testing:** unit tests per activity, workflow tests with the Temporal time-skipping test environment and mocked activities, replay tests with stored histories, agent tests with recorded model output.

### 7.2 Security and guardrails

- **SEC-01 (MUST)** Risky actions need an approval through the workflow Update `decide` (section 5.2): send mail, delete mail, RSVP (accept, decline, tentative), create or change calendar entries. – *test per action type*
- **SEC-02 (MUST)** No mail content, addresses, subjects or names in logs, search attributes, workflow summaries or details. Payloads are encrypted by the payload codec. – *review, log test*
- **SEC-03 (MUST)** Allowed without approval: read, classify, flag, move into configured folders, create drafts.
- **SEC-04 (MUST)** Every action that changes the mailbox or calendar is recorded in the workflow history with its reason.
- **ACT-05 (MUST)** Risky actions run only in activities whose input contains an approved `Decision`; they reject input without it. – *test per action type*
- **AG-05 (MUST)** Send only the data the task needs to the model. Mail content goes only to models approved in the agent's `agent.yaml`. – *review*

## 8. Risks and open points

| # | Topic | Status |
|---|---|---|
| 1 | Python tooling | proposed (section 3) |
| 2 | Language for later services and scripts | open, decided per service |
| 3 | LLM agent runtime (opencode as subprocess, pydantic-ai, both) | open |
| 4 | Encryption key handling for the payload codec | open |
| 5 | Codec server decodes summaries and details in the Web UI | to verify |
| 6 | Approval channel after the Web UI (own page, ntfy, Matrix, Telegram) | open |
| 7 | IMAP IDLE listener instead of polling | later |
