# Architecture: living log

Update this at the end of every milestone: what was added, why, what surprised you, what you'd do differently.

## Current architecture

Local infrastructure only (no services yet). Target architecture is in [ROADMAP.md](../ROADMAP.md#the-system).

- `docker-compose.yml`: Postgres 16, RabbitMQ 4 (management), Redis 7, Floci (AWS emulator, `hybrid` storage, Docker socket mounted for container-backed services like Lambda)
- NestJS monorepo (`nest-cli.json` with `monorepo: true`): `apps/api-gateway` + the default `apps/hireflow` (removed or renamed in M2)

## Log

### M0: Environment (done 2026-12-02)
- Installed WSL2, Docker Desktop, pnpm, Nest CLI, AWS CLI v2, kubectl, kind, Helm.
- All 4 compose services come up healthy. `aws s3 mb/ls` against Floci works with dummy `test` credentials, `redis-cli ping` → `PONG`, and the RabbitMQ UI is reachable.
- kind created a single-node cluster (Kubernetes v1.37). The node shows `NotReady` for its first ~30–60 s while the CNI (network plugin) starts. That's normal; wait before checking `kubectl get nodes`.
- Nest CLI v12 scaffold: **ESM-only** (relative imports end in `.js`, no `__dirname`), **Vitest** instead of Jest, **oxlint** instead of ESLint, **Rspack** builder. It also installs the official NestJS agent skills (`.agents/`, `.claude/skills/`, `AGENTS.md`).

## Limitations & next steps (finish in M8)
- 
