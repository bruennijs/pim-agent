# AGENTS.md – contracts/

Shared Pydantic v2 models (package `pim_contracts`). Read [architecture](../docs/architecture/architecture.md) section 4.3 first.

## Rules

- **CON-01 (MUST)** Change contracts before the code that uses them; contract changes and their users go into the same change.
- **CON-02 (MUST)** One input model and one output model per workflow, activity and Update.
- **CON-03 (MUST)** Breaking changes (rename, remove, type change, new required field) bump `schema_version`; keep the old model while running workflows may use it.
- **CON-04 (MUST)** No mail bodies or attachments in models passed through Temporal; use references (`MailRef`).
- **CON-05 (MUST)** Models are pure data: no I/O, no imports from `workflows/`, `workers/` or `agents/`. They must be importable inside the Temporal workflow sandbox.
- **CON-06 (SHOULD)** Use `Literal` or `Enum` for closed value sets, `frozen=True` where possible, and field descriptions (they become JSON Schema docs for agents).
- **CON-07 (MUST)** Exported JSON Schemas are regenerated with every contract change.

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
