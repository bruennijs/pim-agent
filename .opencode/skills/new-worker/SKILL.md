---
name: new-worker
description: Create a new activity worker package in pim-agent under workers/ (task queue, activities, ports, tests). Use when a new external system or process boundary is needed.
---

# New worker

Read first: `AGENTS.md`, `workers/AGENTS.md`, architecture sections 4.3, 4.4 and 7.2.

1. **Decide** whether an existing worker can host the activities. Create a new worker only for a new external system, a new runtime location (cloud or local) or different scaling.
2. **Create** `workers/<name>/` with `pyproject.toml`, `src/pim_worker_<name>/{activities.py,ports.py,main.py}`, `tests/`. Add it to the uv workspace.
3. **Task queue:** `<domain>-<name>.v1` (ACT-03). Use the pydantic data converter and the payload codec in the client.
4. **Ports:** put protocol access behind an interface in `ports.py`; tests use fakes.
5. **Activities:** one input model, one output model; idempotent (ACT-01); timeouts and heartbeats (ACT-02); errors as exceptions (ACT-04); no personal data in logs.
6. **Config:** credentials only from environment variables; document their names in the worker `README.md`.
7. **Run:** the worker starts with `python -m pim_worker_<name>` and reads all configuration from environment variables (architecture 6.1). Add it to `deploy/` (Compose, Helm) only when a deployment beyond local processes exists.
8. **Tests:** activity tests with the Temporal activity test environment and fakes.
9. Run `make check`.
