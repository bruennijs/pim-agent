# AGENTS.md – pim-agent

Rules for every human and AI agent that changes this repository. Read this file first. Rules marked **MUST** are binding; **SHOULD** may be broken only with a written reason in the change; **MAY** is optional.

## Purpose

pim-agent is a personal assistant for email and calendar (mailbox.org via IMAP, SMTP, CalDAV, CardDAV). Temporal workflows coordinate the processing of each mail. Workers do the work: deterministic code first, LLM agents only where needed. A human approves every risky action.

Scope of the first stage: use cases 1.1, 1.2, 1.3, 3.1, 3.3, 4.1, 4.2, 4.4, 5.1, 5.2 in [research/email-assistant-use-cases.md](research/email-assistant-use-cases.md).

## Where to find what

| Path | Content | Area rules |
|---|---|---|
| `contracts/` | Pydantic models shared by all components | [`CON-06`](contracts/AGENTS.md) |
| `workflows/` | Temporal workflow code (coordinator) | [`WF-07`](workflows/AGENTS.md) |
| `workers/` | Activity workers: `imap`, `caldav`, `smtp`, `hitl`, … | – |
| `agents/` | LLM agent definitions: prompts, rules, context | – |
| `deploy/` | Docker Compose, minikube, Helm | – |
| `.opencode/skills/` | Step-by-step guides for recurring tasks | – |
| `research/` | Background and evaluations (German), not binding | – |

This file holds the rules that apply everywhere. The area `AGENTS.md` files hold layout and area code-style rules.

## Technology (fixed)

- Orchestration: **Temporal**
- Workflows, workers and contracts: **Python**, Temporal Python SDK, **Pydantic v2**
- Services and scripts in other languages: allowed later, only after the maintainer decides

## Core principles

1. **Workflows coordinate, activities work.** A workflow decides what happens next. All I/O, all LLM calls and all side effects run in activities.
2. **Deterministic first.** Use an LLM only when rules or code cannot solve the task.
3. **Human in the loop for risky actions.** Agents propose; humans approve.
4. **Contracts first.** Change the Pydantic contract before the code that uses it.
5. **Privacy by default.** Mail content never leaves the encrypted payload.

## Rules

Format: `ID (level)` rule – *check*.

### General

- **GEN-01 (MUST)** Everything in the repository is written in English: code, comments, docs, commit messages. Exception: `research/`. – *review*
- **GEN-02 (MUST)** If a task needs a change to the architecture or to a rule in any `AGENTS.md`, stop and describe the proposed change to the user instead of making it. – *review*
- **GEN-03 (MUST)** No secrets in the repository. Credentials come from the environment (1Password injects them). – *secret scan in CI*
- **GEN-04 (SHOULD)** Small changes: one workflow, worker or agent per change.
- **GEN-05 (MUST)** Do not add a dependency with a license that is not OSI-approved (for example SUL, BUSL, SSPL, ELv2). – *license check in CI*
- **GEN-06 (MUST)** Before you create or change files in an area from the table above, read that area's `AGENTS.md`, also when the folder is still empty. – *review*

## Definition of done

- [ ] Contracts updated first, with `schema_version` bumped on breaking changes
- [ ] Tests: unit tests, workflow tests with the Temporal test environment, replay test for workflows
- [ ] `make check` passes (format, lint, types, tests) – to be created with the first package
- [ ] Docs updated
- [ ] Needed architecture or rule changes proposed to the user, not made
- [ ] No rule in this file violated, or the violation of a SHOULD rule is explained

## Skills

Use the skill when the task matches: `new-workflow`, `new-worker`, `add-llm-agent` (in `.opencode/skills/`). The skill `architecture` is available only to agents that are allowed to use it in `opencode.jsonc`.
