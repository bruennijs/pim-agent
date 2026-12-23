---
name: add-llm-agent
description: Add an LLM agent to pim-agent (agent.yaml, prompt, rules, test cases) that runs as an activity. Use only when rules or code cannot solve the task.
---

# Add an LLM agent

Read first: `AGENTS.md`, `agents/AGENTS.md`, architecture sections 4.3, 4.4, 5.2 and 7.2.

1. **Justify:** write in `agents/<name>/README.md` why rules or code are not enough.
2. **Create** `agents/<name>/` with `agent.yaml`, `prompt.md`, `rules.md`, `README.md`, `cases/`.
3. **Output:** the agent returns its output contract inside a `TaskResult` with `confidence`, `reasons` and `proposed_actions`. It never executes risky actions.
4. **Data:** send only fields the task needs; allowed models are listed in `agent.yaml`.
5. **Activity:** the worker activity calls the agent runtime, validates the output against the contract, heartbeats while the agent runs.
6. **Tests:** cases in `cases/` run without network (recorded or fake model).
7. Run `make check`.
