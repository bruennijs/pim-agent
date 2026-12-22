# AGENTS.md – pim-agent

Rules for every human and AI agent that changes this repository. Read this file first. Rules marked **MUST** are binding; **SHOULD** may be broken only with a written reason in the change; **MAY** is optional.

## Purpose

pim-agent is a personal assistant for email and calendar (mailbox.org via IMAP, SMTP, CalDAV, CardDAV). Temporal workflows coordinate the processing of each mail. Workers do the work: deterministic code first, LLM agents only where needed. A human approves every risky action.

Scope of the first stage: use cases 1.1, 1.2, 1.3, 3.1, 3.3, 4.1, 4.2, 4.4, 5.1, 5.2 in [research/email-assistant-use-cases.md](research/email-assistant-use-cases.md).

## Where to find what

| Path | Content | Area rules |
|---|---|---|
| `docs/architecture/architecture.md` | Binding target architecture – the only architecture source | – |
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

- Orchestration: **Temporal**
- Workflows, workers and contracts: **Python**, Temporal Python SDK, **Pydantic v2**
- Services and scripts in other languages: allowed later, only after the maintainer decides

Details: [architecture](docs/architecture/architecture.md) section 3.

## Core principles

1. **Workflows coordinate, activities work.** A workflow decides what happens next. All I/O, all LLM calls and all side effects run in activities.
2. **Capabilities, not implementations.** A workflow calls a capability (for example `mail.classify`). The manifest in `capabilities/` decides whether a rule, script, service, LLM agent or a cascade does the work (architecture 4.3).
3. **Deterministic first.** Use an LLM only when rules or code cannot solve the task. Every LLM result has a path to be replaced by deterministic code later.
4. **Human in the loop for risky actions.** Agents propose; humans approve (architecture 5.2).
5. **Contracts first.** Change the Pydantic contract before the code that uses it (architecture 4.4).
6. **Privacy by default.** Mail content never leaves the encrypted payload.

## Rules

Format: `ID (level)` rule – *check*.

### General

- **GEN-01 (MUST)** Everything in the repository is written in English: code, comments, docs, commit messages. Exception: `research/`. – *review*
- **GEN-02 (MUST)** Do not read or change `docs/adr/`; it is the maintainer's decision log. `docs/architecture/architecture.md` is the only architecture source. If a task needs a change to the architecture or to a rule in any `AGENTS.md`, stop and describe the proposed change to the user instead of making it. – *permission deny in `opencode.jsonc`, review*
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
- [ ] Needed architecture or rule changes proposed to the user, not made
- [ ] No rule in this file violated, or the violation of a SHOULD rule is explained

## Skills

Use the skill when the task matches: `new-capability`, `new-workflow`, `new-worker`, `add-llm-agent` (in `.opencode/skills/`).
