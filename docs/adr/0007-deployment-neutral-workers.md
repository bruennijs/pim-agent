# 0007 – Deployment-neutral worker processes

- Status: Proposed
- Date: 2026-12-22
- Affects rules: none yet (architecture sections 1 and 6; `deploy/`)

## Context

The architecture said "coordinator in the cloud, local workers in minikube". This fixes the location too early. During development the workflow worker (coordinator) should run as a plain Python process on the developer machine; later the same code should run in the cloud or in minikube as a container with a Helm deployment.

## Decision

- Every worker, including the workflow worker (coordinator), is a plain Python process started with one command (`python -m <package>`, for example `python -m pim_workflows`).
- A worker gets all configuration from environment variables: Temporal address, namespace, TLS files, task queue, credentials. No config files with environment-specific values, no hard-coded hosts.
- A worker has no local state; it can be stopped, restarted and run with several replicas at any time.
- A worker stops cleanly on SIGTERM (finish or hand back running tasks).
- Where a worker runs is a deployment choice, not an architecture choice: local process, Docker container, Helm deployment in minikube or in the cloud. The code does not change.
- Workers that need the local machine (browser, human in the loop) run where that machine is; all other workers may run anywhere.
- Each worker can be packaged as a container image from the same code; `deploy/` holds Compose files and Helm charts, added when needed.

## Options considered

1. Fixed locations (coordinator in the cloud, rest local) – simple picture, but blocks local development and later moves.
2. Deployment-neutral processes (chosen) – one code base for all locations; requires discipline with configuration.

## Consequences

- Positive: start locally with `temporal server start-dev` and plain processes; containerise and deploy with Helm later without code changes.
- Negative: configuration through environment variables must be documented per worker.
- Follow-up: changes to `docs/architecture/architecture.md` sections 1 and 6 (without naming this ADR); Dockerfile and Helm chart when the first deployment beyond stage 0 is needed.
