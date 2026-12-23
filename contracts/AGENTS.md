# AGENTS.md – contracts/

Shared Pydantic v2 models (package `pim_contracts`).

## Rules

- **CON-06 (SHOULD)** Use `Literal` or `Enum` for closed value sets, `frozen=True` where possible, and field descriptions (they become JSON Schema docs for agents).

## Layout (planned)

```text
contracts/
├── pyproject.toml
└── src/pim_contracts/
    ├── envelope.py     # TaskInput, TaskResult, ProposedAction, Decision
    ├── mail.py         # MailRef, MailMetadata, Classification, ...
    ├── calendar.py     # Invitation, CalendarEvent, ...
    └── extraction.py   # Invoice, Order, ...
```
