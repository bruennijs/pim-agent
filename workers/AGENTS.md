# AGENTS.md – workers/

Activity workers. Each subfolder is one worker process and one package: `imap`, `smtp`, `caldav`, `hitl`, …

Credentials: see GEN-03 in the root `AGENTS.md`; document required environment variables in the worker `README.md`.

## Worker layout (planned)

```text
workers/<name>/
├── pyproject.toml
├── src/pim_worker_<name>/
│   ├── activities.py
│   ├── ports.py
│   └── main.py          # Worker(task_queue=..., activities=[...])
└── tests/
```
