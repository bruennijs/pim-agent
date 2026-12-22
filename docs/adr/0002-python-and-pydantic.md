# 0002 – Python and Pydantic for workflows, workers and contracts

- Status: Accepted (tooling section: Proposed)
- Date: 2026-12-22
- Affects rules: WF-01, ACT-04, contracts

## Context

Temporal offers SDKs for several languages. Workflows, activity workers and the shared data contracts need one language so that contracts are written once. The LLM ecosystem (pydantic-ai, OpenAI Agents SDK, mail and iCalendar libraries) is strongest in Python.

## Decision

- Workflows, activity workers and contracts are written in **Python** with the **Temporal Python SDK**.
- Contracts are **Pydantic v2** models; the clients and workers use `temporalio.contrib.pydantic.pydantic_data_converter`.
- Services and scripts in other languages are allowed later. Each one gets its own ADR that defines the language, how it is called (script contract or own task queue) and how contracts are shared (JSON Schema exported from Pydantic).

### Tooling (Proposed)

- `uv` workspace with one package per folder (`contracts`, `workflows`, `workers/*`)
- `ruff` for format and lint, `pyright` or `mypy` (strict) for types, `pytest` for tests
- `make check` runs all of them

## Options considered

1. Python – best LLM and mail library support, Pydantic. Weaker static typing.
2. TypeScript – good SDK and typing; fewer mail/iCalendar libraries.
3. Go – fast and robust; more code for LLM integration.

## Consequences

- Positive: one language for coordinator and workers; contracts shared as Python package and exportable as JSON Schema.
- Negative: Python workflow sandbox restricts imports in workflow code; pass-through imports needed for contracts.
- Follow-up: decide tooling (accept or change the section above) with the first package.
