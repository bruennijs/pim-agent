# 0004 – Capabilities with replaceable implementations

- Status: Proposed
- Date: 2026-12-22
- Affects rules: WF-04, AG-01, principle 2 and 3

## Context

Many tasks start with an LLM because it is fast to build, but later should run as rules, shell scripts or own services: cheaper, faster, deterministic and testable. Workflows must not change when the implementation changes.

## Decision

- A **capability** is a named unit of work with an input and an output contract, for example `mail.classify`. Names: `<domain>.<verb>[_<object>]`.
- Each capability has a manifest `capabilities/<name>.yaml`:

```yaml
capability: mail.classify
schema_version: 1
input: pim_contracts.mail.ClassifyInput
output: pim_contracts.mail.Classification
implementation:
  kind: cascade            # rule | script | service | llm-agent | cascade
  steps:
    - kind: rule
      ref: workers/rules/mail_classify.py
    - kind: llm-agent
      ref: agents/mail-classifier
      when: previous.confidence < 0.8
task_queue: mail-classify.v1
timeouts:
  start_to_close: 2m
```

- Workflows call capabilities through one capability client in `workflows/`. The client maps the capability to activity name and task queue.
- The result records which implementation produced it (`implementation` field).
- **Script contract:** JSON on stdin, JSON on stdout (`TaskResult`), logs on stderr. Exit code 0 = result on stdout; 2 = invalid input (non-retryable); 75 = temporary failure (retryable); other = failure (retryable).
- **Path from LLM to deterministic:** log LLM results with reasons, collect them as test cases, write a rule or script, run it in a cascade before the LLM, remove the LLM when the rule covers enough cases.

## Options considered

1. Activities named per implementation – simple, but workflows change with every replacement.
2. Capability indirection (chosen) – one more layer, but workflows stay stable.

## Consequences

- Positive: implementations can be swapped and compared; deterministic first.
- Negative: manifest and client add code; manifest changes need validation.
- Follow-up: manifest schema and validation in `make check`.
