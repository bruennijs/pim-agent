# 0006 – Versioned Pydantic contracts

- Status: Proposed
- Date: 2026-12-22
- Affects rules: principle 5, ACT-01, ACT-04, SEC-02

## Context

Workflows, workers, scripts, services and LLM agents exchange data. Temporal transports payloads but does not define their shape. Temporal recommends one parameter object per workflow and activity and limits a single payload to 2 MB.

## Decision

- All shared types live in `contracts/` (package `pim_contracts`) as Pydantic v2 models.
- Every workflow, activity and Update takes **one** model as input and returns one model.
- Envelope types:
  - `TaskInput`: `capability`, `schema_version`, `input`, `context_refs`, `policy`, `idempotency_key`
  - `TaskResult`: `outcome` (`done` | `not_applicable` | `needs_approval`), `output`, `proposed_actions`, `confidence`, `reasons`, `implementation`
  - `ProposedAction`, `Decision`
- Large data (mail bodies, attachments) is not passed in payloads; pass references (`MailRef`: account, folder, UID, UIDVALIDITY) and let the activity load the data.
- Technical failures are exceptions (`ApplicationError`, `non_retryable` where appropriate), not result values.
- Versioning: additive changes keep `schema_version`; breaking changes bump it and keep the old model until no running workflow uses it.
- JSON Schemas are exported from the models for non-Python implementations.
- All payloads are encrypted by a payload codec; the codec server is run locally only.

## Consequences

- Positive: one source of truth; validation at every boundary; language-neutral via JSON Schema.
- Negative: contract changes must be coordinated with running workflows.
- Follow-up: schema export and a compatibility test in `make check`.
