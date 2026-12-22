# AGENTS.md – pim-agent

Rules for every human and AI agent that changes this repository. Read this file first. Rules marked **MUST** are binding; **SHOULD** may be broken only with a written reason in the change; **MAY** is optional.

## Purpose

pim-agent is a personal assistant for email and calendar (mailbox.org via IMAP, SMTP, CalDAV, CardDAV). Temporal workflows coordinate the processing of each mail. Workers do the work: deterministic code first, LLM agents only where needed. A human approves every risky action.

Scope of the first stage: use cases 1.1, 1.2, 1.3, 3.1, 3.3, 4.1, 4.2, 4.4, 5.1, 5.2 in [research/email-assistant-use-cases.md](research/email-assistant-use-cases.md).

## Where to find what

| Path | Content | Area rules |
|---|---|---|
| `docs/architecture/architecture.md` | Target architecture (arc42, lean) | – |
| `docs/adr/` | Architecture decisions (ADR), binding once *Accepted* | – |
| `contracts/` | Pydantic models shared by all components | [`CON-*`](contracts/AGENTS.md) |
| `workflows/` | Temporal workflow code (coordinator) | [`WF-*`](workflows/AGENTS.md) |
| `workers/` | Activity workers: `imap`, `caldav`, `smtp`, `scripts`, `hitl`, … | [`ACT-*`](workers/AGENTS.md) |
| `agents/` | LLM agent definitions: prompts, rules, context | [`AG-*`](agents/AGENTS.md) |
| `capabilities/` | One manifest per capability: which implementation runs | [`CAP-*`](capabilities/AGENTS.md) |
| `deploy/` | Docker Compose, minikube, Helm | – |
| `.opencode/skills/` | Step-by-step guides for recurring tasks | – |
| `research/` | Background and evaluations (German), not binding | – |

This file holds the rules that apply everywhere. Rules for one area live only in that area's `AGENTS.md`.

## Technology (fixed)

- Orchestration: **Temporal** ([ADR-0001](docs/adr/0001-temporal-as-orchestrator.md))
- Workflows, workers and contracts: **Python**, Temporal Python SDK, **Pydantic v2** ([ADR-0002](docs/adr/0002-python-and-pydantic.md))
- Services and scripts in other languages: allowed later, each one needs its own ADR

## Core principles

1. **Workflows coordinate, activities work.** A workflow decides what happens next. All I/O, all LLM calls and all side effects run in activities.
2. **Capabilities, not implementations.** A workflow calls a capability (for example `mail.classify`). The manifest in `capabilities/` decides whether a rule, script, service, LLM agent or a cascade does the work ([ADR-0004](docs/adr/0004-capabilities-with-replaceable-implementations.md)).
3. **Deterministic first.** Use an LLM only when rules or code cannot solve the task. Every LLM result has a path to be replaced by deterministic code later.
4. **Human in the loop for risky actions.** Agents propose; humans approve ([ADR-0005](docs/adr/0005-guardrails-and-approvals.md)).
5. **Contracts first.** Change the Pydantic contract before the code that uses it ([ADR-0006](docs/adr/0006-contracts.md)).
6. **Privacy by default.** Mail content never leaves the encrypted payload.

## Rules

Format: `ID (level)` rule – *check*.

### General

- **GEN-01 (MUST)** Everything in the repository is written in English: code, comments, docs, commit messages, ADRs. Exception: `research/`. – *review* ([ADR-0003](docs/adr/0003-english-only.md))
- **GEN-02 (MUST)** A change that breaks or changes a rule in this file or in an area `AGENTS.md` needs a new or updated ADR in the same change. – *review*
- **GEN-03 (MUST)** No secrets in the repository. Credentials come from the environment (1Password injects them). – *secret scan in CI*
- **GEN-04 (SHOULD)** Small changes: one capability, workflow or worker per change.
- **GEN-05 (MUST)** Do not add a dependency with a license that is not OSI-approved (for example SUL, BUSL, SSPL, ELv2). – *license check in CI*
- **GEN-06 (MUST)** Before you create or change files in an area from the table above, read that area's `AGENTS.md`, also when the folder is still empty. – *review*

### Guardrails and security

- **SEC-01 (MUST)** Risky actions need an approval through the workflow Update `decide`: send mail, delete mail, accept or decline invitations (RSVP), create or change calendar entries. – *test per action type*
- **SEC-02 (MUST)** No mail content, addresses, subjects or names in logs, search attributes, workflow summaries or details. Payloads are encrypted by the payload codec. – *review, log test*
- **SEC-03 (MUST)** Allowed without approval: read, classify, flag, move into configured folders, create drafts.
- **SEC-04 (MUST)** Every action that changes the mailbox or calendar is recorded in the workflow history with its reason.

## Definition of done

- [ ] Contracts updated first, with `schema_version` bumped on breaking changes
- [ ] Tests: unit tests, workflow tests with the Temporal test environment, replay test for workflows
- [ ] `make check` passes (format, lint, types, tests) – to be created with the first package
- [ ] Capability manifest and docs updated
- [ ] ADR added or updated if a rule or the architecture changes
- [ ] No rule in this file violated, or the violation of a SHOULD rule is explained

## Skills

Use the skill when the task matches: `new-capability`, `new-workflow`, `new-worker`, `add-llm-agent`, `write-adr` (in `.opencode/skills/`).
