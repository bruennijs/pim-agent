# Architecture – pim-agent

Lean [arc42](https://arc42.org). This document is the **condensed, binding target architecture** for implementation. It is derived from the architecture decisions kept by the maintainer; every accepted decision changes this document in the same change. Do not look for further architecture sources. Items marked *(proposed)* are not yet decided; implement them as described, but expect changes.

Binding rules: [AGENTS.md](../../AGENTS.md) and the area `AGENTS.md` files.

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
| imap/smtp|   |  caldav /  |   | scripts and  |   |  LLM agents  |
|  worker  |   |  carddav   |   |  services    |   |  (opencode,  |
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
| Work units | Capabilities with replaceable implementations *(proposed)* |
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
│   ├── scripts/              # runs shell scripts behind a capability
│   └── hitl/                 # later: small approval page
├── agents/                   # LLM agent definitions
├── capabilities/             # one manifest per capability
├── deploy/                   # compose, minikube, helm
└── docs/architecture/
```

### 4.2 Workflows

- `MailWorkflow` – one execution per mail (ID `mail-<hash of Message-ID>`). Steps: fetch metadata → classify (1.1) → prioritise (1.2) → extract (5.1, 5.2) → plan actions → wait for approvals → execute approved actions → file (1.3).
- `InvitationWorkflow` – child workflow for ICS invitations (4.1): check conflicts, propose RSVP, wait for approval, send iMIP reply.
- `FollowUpWorkflow` – started by a schedule (3.3): compare sent mails with replies, create follow-up drafts.
- `MailboxPollWorkflow` – started by a Temporal Schedule; lists new mails and starts `MailWorkflow` per mail. Duplicate starts are rejected by the workflow ID.

### 4.3 Capabilities *(proposed)*

A capability is a named unit of work with an input and output contract. Name: `<domain>.<verb>[_<object>]`, for example `mail.classify`, `mail.extract_invoice`, `calendar.find_conflicts`, `mail.draft_reply`. Workflows call capabilities through one capability client in `workflows/`; the client maps a capability to activity name and task queue. Workflows never change when the implementation changes.

| Kind | Example |
|---|---|
| `rule` | sender in VIP list → priority high |
| `script` | shell script behind the script contract |
| `service` | own microservice behind its own task queue |
| `llm-agent` | prompt plus rules in `agents/<name>/` |
| `cascade` | try `rule`, fall back to `llm-agent` below a confidence threshold |

**Manifest** `capabilities/<name>.yaml`:

```yaml
capability: mail.classify
schema_version: 1
input: pim_contracts.mail.ClassifyInput
output: pim_contracts.mail.Classification
implementation:
  kind: cascade            # rule | script | service | llm-agent | cascade
  steps:
    - kind: rule
      ref: workers/rules/mail_classify.py
    - kind: llm-agent
      ref: agents/mail-classifier
      when: previous.confidence < 0.8
proposes: []               # risky action types, e.g. [send, rsvp]
task_queue: mail-classify.v1
timeouts:
  start_to_close: 2m
```

**Script contract:** JSON `TaskInput` on stdin, JSON `TaskResult` on stdout, logs on stderr. Exit code 0 = result on stdout; 2 = invalid input (non-retryable); 75 = temporary failure (retryable); other = failure (retryable).

**From LLM to deterministic:** record LLM results with reasons, turn them into test cases, write a rule or script, run it in a cascade before the LLM, remove the LLM when the rule covers enough cases. The `implementation` field of every result shows which implementation produced it.

### 4.4 Contracts *(proposed)*

All shared types live in `contracts/` (package `pim_contracts`).

- Every workflow, activity and Update takes **one** model and returns one model.
- `TaskInput` – `capability`, `schema_version`, `input`, `context_refs`, `policy`, `idempotency_key`
- `TaskResult` – `outcome` (`done`, `not_applicable`, `needs_approval`), `output`, `proposed_actions`, `confidence`, `reasons`, `implementation`
- `ProposedAction` – `action_id`, `type` (`send`, `delete`, `rsvp`, `calendar_create`, `calendar_update`), `payload`, `reason`
- `Decision` – `action_id`, `decision` (`approve`, `reject`), optional `comment`
- Domain types: `MailRef` (account, folder, UID, UIDVALIDITY), `MailMetadata`, `Classification`, `Invoice`, `Order`, `Invitation`, `CalendarEvent`
- Mail bodies and attachments are never passed through Temporal (2 MB payload limit, privacy); pass `MailRef` and load the data in the activity.
- Technical failures are exceptions (`ApplicationError`, `non_retryable=True` for invalid input), not result values.
- Versioning: additive changes keep `schema_version`; breaking changes bump it and keep the old model while running workflows may use it.
- JSON Schemas are exported from the models for non-Python implementations.

## 5. Runtime view

### 5.1 New mail

1. `MailboxPollWorkflow` (schedule, every few minutes) calls `mail.list_new`.
2. For each new mail it starts `MailWorkflow` with ID `mail-<hash>`; an existing ID means already processed.
3. `MailWorkflow` runs capabilities as activities and sets its current details for the Web UI.
4. Allowed actions run directly; risky actions become `ProposedAction`s (see 5.2).
5. The workflow waits on `workflow.wait_condition` until every proposal has a `Decision`, or the timeout expires.
6. Approved actions run as activities; the workflow ends with a summary.

Later option: an IMAP IDLE listener that uses Signal-With-Start instead of polling.

### 5.2 Approval *(proposed)*

- **Allowed without approval:** read, classify, flag, move into configured folders, create drafts.
- **Only after approval:** send mail, delete mail, RSVP (accept, decline, tentative), create or change calendar entries.
- The workflow keeps the open proposals, sets search attribute `NeedsApproval = true` and updates its current details.
- Query `pending_approvals` returns open proposals.
- Update `decide` takes `Decision` (`{"action_id": "...", "decision": "approve" | "reject"}`); a validator rejects unknown or already decided IDs.
- No decision within 7 days counts as `reject`.
- Each approved action runs as its own activity with the `Decision` in its input; the activity rejects input without an approval.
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

- **Visibility:** static summary and current details per workflow, activity summaries, 2–3 search attributes without personal data (for example `Category`, `NeedsApproval`, `UseCase`).
- **Privacy:** payload codec encrypts all payloads; a local codec server decodes them for the Web UI.
- **Write protection in the UI:** terminate and reset disabled; signals and updates stay enabled for approvals.
- **Secrets:** app passwords from 1Password via environment variables.
- **Observability:** structured logs without personal data; Temporal metrics.
- **Testing:** unit tests per capability, workflow tests with the Temporal time-skipping test environment, replay tests with stored histories, agent tests with recorded model output.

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
