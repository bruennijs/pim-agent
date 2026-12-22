# Architecture – pim-agent

Lean [arc42](https://arc42.org). Binding rules live in [AGENTS.md](../../AGENTS.md); decisions and their reasons live in [docs/adr](../adr/). Background research (German): [research/](../../research/).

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
- Runs in two places: coordinator in the cloud, local workers (browser, human in the loop) in minikube.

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

| Topic | Decision | ADR |
|---|---|---|
| Orchestration | Temporal; one workflow execution per mail | [0001](../adr/0001-temporal-as-orchestrator.md) |
| Language | Python for workflows, workers, contracts | [0002](../adr/0002-python-and-pydantic.md) |
| Language of the repo | English | [0003](../adr/0003-english-only.md) |
| Work units | Capabilities with replaceable implementations | [0004](../adr/0004-capabilities-with-replaceable-implementations.md) |
| Safety | Guardrails, approvals through workflow Updates | [0005](../adr/0005-guardrails-and-approvals.md) |
| Data | Versioned Pydantic contracts, encrypted payloads | [0006](../adr/0006-contracts.md) |

## 4. Building blocks

### 4.1 Monorepo

```text
pim-agent/
├── AGENTS.md
├── pyproject.toml            # uv workspace root (proposed)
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
└── docs/
```

### 4.2 Workflows

- `MailWorkflow` – one execution per mail (ID `mail-<hash of Message-ID>`). Steps: fetch metadata → classify (1.1) → prioritise (1.2) → extract (5.1, 5.2) → plan actions → wait for approvals → execute approved actions → file (1.3).
- `InvitationWorkflow` – child workflow for ICS invitations (4.1): check conflicts, propose RSVP, wait for approval, send iMIP reply.
- `FollowUpWorkflow` – started by a schedule (3.3): compare sent mails with replies, create follow-up drafts.
- `MailboxPollWorkflow` – started by a Temporal Schedule; lists new mails and starts `MailWorkflow` per mail. Duplicate starts are rejected by the workflow ID.

### 4.3 Capabilities

A capability is a named unit of work with an input and output contract, for example `mail.classify`, `mail.extract_invoice`, `calendar.find_conflicts`, `mail.draft_reply`. Each capability has a manifest in `capabilities/<name>.yaml` that selects the implementation:

| Kind | Example |
|---|---|
| `rule` | sender in VIP list → priority high |
| `script` | shell script that reads JSON on stdin and writes JSON on stdout |
| `service` | own microservice behind its own task queue |
| `llm-agent` | prompt plus rules in `agents/<name>/` |
| `cascade` | try `rule`, fall back to `llm-agent` below a confidence threshold |

Details: [ADR-0004](../adr/0004-capabilities-with-replaceable-implementations.md).

### 4.4 Contracts

See [ADR-0006](../adr/0006-contracts.md). Core types in `contracts/`:

- `TaskInput` – `capability`, `schema_version`, `input`, `context_refs`, `policy`, `idempotency_key`
- `TaskResult` – `outcome` (`done`, `not_applicable`, `needs_approval`), `output`, `proposed_actions`, `confidence`, `reasons`, `implementation`
- `ProposedAction` – `action_id`, `type` (`send`, `delete`, `rsvp`, `calendar_create`, …), `payload`, `reason`
- `Decision` – `action_id`, `decision` (`approve`, `reject`), optional `comment`
- Domain types: `MailRef`, `MailMetadata`, `Classification`, `Invoice`, `Order`, `Invitation`, `CalendarEvent`

## 5. Runtime view

### 5.1 New mail

1. `MailboxPollWorkflow` (schedule, every few minutes) calls `mail.list_new`.
2. For each new mail it starts `MailWorkflow` with ID `mail-<hash>`; an existing ID means already processed.
3. `MailWorkflow` runs capabilities as activities and sets its current details for the Web UI.
4. Allowed actions (SEC-03) run directly. Risky actions (SEC-01) become `ProposedAction`s.
5. The workflow waits on `workflow.wait_condition` until every proposal has a `Decision` via the Update `decide`, or a timeout expires (default: reject).
6. Approved actions run as activities; the workflow ends with a summary.

Later option: an IMAP IDLE listener that uses Signal-With-Start instead of polling.

### 5.2 Approval

- Query `pending_approvals` returns open proposals.
- Update `decide` takes `{"action_id": "...", "decision": "approve" | "reject"}`; a validator rejects unknown IDs.
- Stage 0: Temporal Web UI (Update dialog). Stage 1: own page in `workers/hitl` that lists workflows with `NeedsApproval = true`.

## 6. Deployment

| Stage | Setup |
|---|---|
| 0 – local | `temporal server start-dev` (SQLite), workers as local processes |
| 1 – minikube | Temporal (Helm) with PostgreSQL, workers as deployments |
| 2 – distributed | Temporal in the cloud, local workers (browser, HITL) in minikube connect via mTLS |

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
| 1 | Python tooling (uv workspace, ruff, mypy or pyright, pytest) | proposed in ADR-0002 |
| 2 | Language for later services and scripts | open, ADR per service |
| 3 | LLM agent runtime (opencode as subprocess, pydantic-ai, both) | open |
| 4 | Encryption key handling for the payload codec | open |
| 5 | Codec server decodes summaries and details in the Web UI | to verify |
| 6 | Approval channel after the Web UI (own page, ntfy, Matrix, Telegram) | open |
| 7 | IMAP IDLE listener instead of polling | later |
