# AGENTS.md – agents/

LLM agent definitions.

## Layout

```text
agents/<name>/
├── agent.yaml        # activity, runtime (opencode | pydantic-ai), model, limits
├── prompt.md         # system prompt
├── rules.md          # domain rules and examples
├── README.md         # purpose, why LLM, replacement path
└── cases/            # input + expected output pairs
```
