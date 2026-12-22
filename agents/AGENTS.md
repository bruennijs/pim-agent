# AGENTS.md – agents/

LLM agent definitions. An agent is called by an activity in a worker; it never talks to Temporal, the mailbox or the calendar on its own.

## Rules

- **AG-01 (MUST)** An agent returns a `TaskResult` with `confidence`, `reasons` and `proposed_actions`. It never performs a risky action (SEC-01).
- **AG-02 (MUST)** Everything that defines the agent is a file in `agents/<name>/` and versioned.
- **AG-03 (SHOULD)** Every agent has test cases in `agents/<name>/cases/` that run in CI without network (recorded or fake model).
- **AG-04 (MUST)** Use an agent only for a capability whose manifest allows `llm-agent` or `cascade`. Document in `README.md` why rules or scripts are not enough yet and how the agent could be replaced.
- **AG-05 (MUST)** Send only the data the task needs to the model. Mail content goes only to models approved in the agent's `agent.yaml`.
- **AG-06 (SHOULD)** Output is validated against the output contract; invalid output is a retryable failure at most twice, then `needs_approval`.

## Layout

```text
agents/<name>/
├── agent.yaml        # capability, runtime (opencode | pydantic-ai), model, limits
├── prompt.md         # system prompt
├── rules.md          # domain rules and examples
├── README.md         # purpose, why LLM, replacement path
└── cases/            # input + expected output pairs
```

The runtime (opencode as subprocess, pydantic-ai or both) is still open ([architecture](../docs/architecture/architecture.md) section 8).
