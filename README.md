# HireFlow

Event-driven job-application platform built with **NestJS microservices**, **RabbitMQ**, **Redis**, **AWS** (S3, SQS, Lambda, DynamoDB, Secrets Manager, emulated locally with [Floci](https://github.com/floci-io/floci)), deployed on **Kubernetes** with Helm.

> 🚧 Work in progress. See [ROADMAP.md](ROADMAP.md) for the milestone roadmap and free learning resources [docs/cheat-sheet.md](docs/cheat-sheet.md) for step-by-step checklists and key commands per milestone, and [docs/architecture.md](docs/architecture.md) for the build log.

Each milestone is developed on its own branch (`M0`, `M1`, …), merged into `main` when its Definition of Done is met, and tagged `mX-done`.

## Status

| Milestone | Status |
|---|---|
| M0 Environment | ✅ |
| M1 AWS fundamentals (Floci) | ⬜ |
| M2 NestJS microservices core | ⬜ |
| M3 RabbitMQ | ⬜ |
| M4 Redis | ⬜ |
| M5 AWS in the app | ⬜ |
| M6 Kubernetes | ⬜ |
| M7 Helm, Terraform, CI | ⬜ |
| M8 Polish & demo | ⬜ |

## Local setup

Prerequisites: Docker Desktop, Node.js LTS + pnpm, AWS CLI v2, kubectl, kind, Helm (see [ROADMAP.md](ROADMAP.md#prerequisites)).

```bash
docker compose up -d     # postgres, rabbitmq, redis, floci (AWS emulator)
pnpm install
pnpm start:dev api-gateway
```

_Grows as the project does (target: one command)._
