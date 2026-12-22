# Architecture Decision Records

Format: [MADR](https://adr.github.io/madr/) (short form), see [0000-template.md](0000-template.md). ADRs are maintained only by the maintainer and the `architect` agent ([.opencode/agents/architect.md](../../.opencode/agents/architect.md)). Other agents have no access; they work from [docs/architecture/architecture.md](../architecture/architecture.md), which the `architect` agent updates in the same change as every ADR.

Status values: `Proposed` → `Accepted` → `Deprecated` or `Superseded by ADR-NNNN`. Only *Accepted* ADRs are binding. Never rewrite an accepted ADR; supersede it with a new one.

| ADR | Title | Status |
|---|---|---|
| [0001](0001-temporal-as-orchestrator.md) | Temporal as orchestrator | Accepted |
| [0002](0002-python-and-pydantic.md) | Python and Pydantic for workflows, workers and contracts | Accepted |
| [0003](0003-english-only.md) | English as the only repository language | Accepted |
| [0004](0004-capabilities-with-replaceable-implementations.md) | Capabilities with replaceable implementations | Proposed |
| [0005](0005-guardrails-and-approvals.md) | Guardrails and approvals through workflow Updates | Proposed |
| [0006](0006-contracts.md) | Versioned Pydantic contracts | Proposed |
| [0007](0007-deployment-neutral-workers.md) | Deployment-neutral worker processes | Proposed |
