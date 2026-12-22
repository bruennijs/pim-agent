---
name: add-llm-agent
description: Add an LLM agent implementation for a capability in pim-agent (agent.yaml, prompt, rules, test cases, replacement path). Use only when rules or scripts cannot solve the task.
---

# Add an LLM agent

Read first: `AGENTS.md`, `agents/AGENTS.md`, `docs/adr/0004-capabilities-with-replaceable-implementations.md`, `docs/adr/0005-guardrails-and-approvals.md`.

1. **Justify:** write in `agents/<name>/README.md` why a rule or script is not enough and how the agent could be replaced later.
2. **Create** `agents/<name>/` with `agent.yaml`, `prompt.md`, `rules.md`, `README.md`, `cases/`.
3. **Output:** the agent returns the capability's output contract inside a `TaskResult` with `confidence`, `reasons` and `proposed_actions`. It never executes risky actions.
4. **Data:** send only fields the task needs; allowed models are listed in `agent.yaml`.
5. **Manifest:** reference the agent in `capabilities/<capability>.yaml`, preferably as the last step of a `cascade` with a confidence threshold.
6. **Activity:** the worker activity calls the agent runtime, validates the output against the contract, heartbeats while the agent runs.
7. **Tests:** cases in `cases/` run without network (recorded or fake model).
8. Run `make check`.
