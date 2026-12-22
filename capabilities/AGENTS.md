# AGENTS.md – capabilities/

One manifest per capability: `capabilities/<capability>.yaml`. Format and meaning: [ADR-0004](../docs/adr/0004-capabilities-with-replaceable-implementations.md).

## Rules

- **CAP-01 (MUST)** File name equals the capability name, for example `mail.classify.yaml`.
- **CAP-02 (MUST)** `input` and `output` reference existing models in `pim_contracts`.
- **CAP-03 (MUST)** `implementation.kind` is one of `rule`, `script`, `service`, `llm-agent`, `cascade`; every `ref` exists.
- **CAP-04 (MUST)** A capability that can produce risky actions lists them under `proposes:`; the workflow handles them per ADR-0005.
- **CAP-05 (SHOULD)** Prefer `rule` or `script`. A `llm-agent` without a cascade needs a reason in the agent `README.md`.

Manifests are validated by `make check`.
