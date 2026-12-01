# HireFlow: Learning Roadmap

HireFlow is a learning project for **cloud-native microservices with NestJS**, covering **AWS, Kubernetes, RabbitMQ and Redis** in a single working system. It is built in gated milestones: each one has a *Definition of Done*, and the next one starts only when that's met.

Everything here is **100% free and runs locally**. You don't need an AWS account or a credit card. If you want to follow the same path, fork the repo and go milestone by milestone. Each one lists free courses, videos and certificates.

**Estimated effort:** ~125 hours (about 6 weeks at 20 h/week).

## Why one project instead of four tutorials

AWS, Kubernetes, Redis and RabbitMQ often show up together in backend job descriptions because together they describe one way of building systems: small services that talk asynchronously, cache aggressively, and run on a container orchestrator in the cloud. Learning them separately gives you four "hello world"s. Learning them inside one system, where each tool solves a problem the previous milestone created, teaches *why* you'd pick each one.

The project also compares two microservice ecosystems. The author previously built microservices with Spring Boot + Eureka. HireFlow shows that on Kubernetes you don't need a discovery server: Kubernetes Services + DNS handle service discovery, and an Ingress replaces the gateway edge. The trade-offs are written down in `docs/decisions.md`.

## The system

A job-application platform. Candidates browse jobs, upload a CV and apply. Recruiters post jobs and get notified. CVs are parsed asynchronously.

| Technology | Role in HireFlow |
|---|---|
| **NestJS microservices** | gateway, auth, jobs, applications, notifications; each owns its data |
| **RabbitMQ** | `application.submitted` events, so the candidate never waits for notifications and a crashed consumer loses nothing |
| **Redis** | job-listing cache, gateway rate limiting, logout token denylist, a distributed lock against double-applying |
| **AWS** (emulated) | S3 for CVs (presigned uploads), S3 → SQS → Lambda CV parser, DynamoDB notification feed, Secrets Manager, CloudWatch Logs |
| **Kubernetes** | the whole system on a local cluster with probes, config, secrets, ingress and autoscaling, packaged with Helm |

```
                    Next.js UI (optional)  /  Swagger
                                 │ HTTP
                    ┌────────────▼────────────┐
                    │  api-gateway (NestJS)   │── Redis: cache, rate-limit, JWT denylist
                    └──┬──────────┬────────┬──┘
           NestJS transport (TCP first, RabbitMQ RPC later)
       ┌───────────────┘          │        └───────────────┐
 auth-service             jobs-service             applications-service
 (users, JWT)             (Postgres)               (Postgres, Redis lock)
                                                          │ publish application.submitted
                                                  ┌───────▼────────┐  topic exchange
                                                  │    RabbitMQ    │──► DLQ (after 3 retries)
                                                  └───────┬────────┘
                                                  notification-service ──► DynamoDB feed

 CV upload:  client ──presigned PUT──► S3 ──event──► SQS ──► Lambda cv-parser ──► result event
 Secrets Manager (DB creds) · CloudWatch Logs          ◄── all AWS pieces run in Floci (localhost:4566)
 Deployed on kind (local Kubernetes) with one Helm chart · CI on GitHub Actions
```

## How it stays free

| Need | Free tool | Notes |
|---|---|---|
| AWS | **[Floci](https://github.com/floci-io/floci)** | Open-source (MIT) AWS emulator, no account needed. Emulates S3, SQS, SNS, DynamoDB, Lambda (real containers), Secrets Manager, Cognito, CloudWatch, API Gateway, EKS and more on `http://localhost:4566`. Any credentials work (`test`/`test`). The same AWS SDK v3 code runs on real AWS once the endpoint override is removed. |
| Kubernetes | **[kind](https://kind.sigs.k8s.io/)** | Real Kubernetes running inside Docker, with the same `kubectl` and Helm workflow as a managed cluster. |
| RabbitMQ / Redis / Postgres | Official Docker images | `rabbitmq:4-management`, `redis:7`, `postgres:16` |
| CI | GitHub Actions | Free for public repos |
| IaC | Terraform | HashiCorp AWS provider pointed at Floci |

**Caveat:** Floci is an emulator. It doesn't cover the AWS console, real IAM permission behavior, VPC networking or billing. HireFlow is *AWS-SDK-compatible and tested against an emulator*, not deployed to AWS. A real AWS deployment is listed as a possible extension.

## Prerequisites

- **Docker Desktop** (WSL2 backend on Windows), ≥ 8 GB RAM allocated
- **Node.js LTS** + pnpm (`corepack enable`)
- **NestJS CLI**: `npm i -g @nestjs/cli`
- **[AWS CLI v2](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)** (works against Floci without an AWS account)
- **kubectl**, **kind**, **Helm** (Windows: `winget install Kubernetes.kubectl Kubernetes.kind Helm.Helm`; macOS: `brew install kubectl kind helm`)
- **Terraform** (from M7)

Start Floci (the Docker socket mount is needed for Lambda, EKS and other container-backed services):
```bash
docker run -d --name floci -p 4566:4566 -v /var/run/docker.sock:/var/run/docker.sock -u root -e FLOCI_STORAGE_MODE=hybrid floci/floci:latest
```

Point the AWS CLI/SDK at it:
```bash
# bash / zsh
export AWS_ENDPOINT_URL=http://localhost:4566 AWS_DEFAULT_REGION=us-east-1 AWS_ACCESS_KEY_ID=test AWS_SECRET_ACCESS_KEY=test
```
```powershell
# PowerShell
$env:AWS_ENDPOINT_URL="http://localhost:4566"; $env:AWS_DEFAULT_REGION="us-east-1"; $env:AWS_ACCESS_KEY_ID="test"; $env:AWS_SECRET_ACCESS_KEY="test"
```
Then `aws s3 mb s3://hello-floci && aws s3 ls`. The Floci web console is at `http://localhost:4566/_floci/ui`.

## Free learning resources

| Milestone | Resource | Certificate/Badge |
|---|---|---|
| M1 | [AWS Skill Builder](https://skillbuilder.aws/): *AWS Cloud Practitioner Essentials* + the free Cloud Practitioner learning plan | ✅ Credly badge ([AWS badges](https://aws.amazon.com/training/badges/)) |
| M1 | [freeCodeCamp: AWS Certified Cloud Practitioner (CLF-C02)](https://www.youtube.com/watch?v=SOTamWNgDKc), Andrew Brown | — |
| M2 | [NestJS docs: Microservices](https://docs.nestjs.com/microservices/basics) | — |
| M2 | [freeCodeCamp: Create microservices with NestJS](https://www.freecodecamp.org/news/create-microservices-with-nestjs/) | — |
| M3 | [RabbitMQ official tutorials 1–5 (JavaScript)](https://www.rabbitmq.com/tutorials) | — |
| M3 | Hussein Nasser: [*RabbitMQ Crash Course*](https://www.youtube.com/results?search_query=hussein+nasser+rabbitmq+crash+course) | — |
| M3 | [CloudAMQP free RabbitMQ Training Course](https://www.cloudamqp.com/blog/free-rabbitmq-training-course.html) | ✅ Free certification |
| M4 | [Redis University](https://university.redis.io/): *Get Started with Redis* | ✅ Certificate (≥ 80% on assessments) |
| M4 | Web Dev Simplified: [*Redis Crash Course*](https://www.youtube.com/results?search_query=web+dev+simplified+redis+crash+course) | — |
| M5 | AWS Skill Builder: *AWS Lambda Foundations*, *Introduction to Amazon S3*, *Getting Started with Amazon SQS*, *Amazon DynamoDB* | Completion certificates |
| M5 | [AWS SDK for JavaScript v3 developer guide](https://docs.aws.amazon.com/sdk-for-javascript/v3/developer-guide/welcome.html) | — |
| M6 | [Linux Foundation LFS158: Introduction to Kubernetes](https://training.linuxfoundation.org/training/introduction-to-kubernetes/) | ✅ [Free Credly badge](https://www.credly.com/org/the-linux-foundation/badge/lfs158-introduction-to-kubernetes) |
| M6 | [TechWorld with Nana: Kubernetes Tutorial for Beginners (4h)](https://www.youtube.com/watch?v=X48VuDVv0do) | — |
| M6 | [kubernetes.io tutorials](https://kubernetes.io/docs/tutorials/) + [kind quick start](https://kind.sigs.k8s.io/docs/user/quick-start/) | — |
| M7 | TechWorld with Nana: [*Helm explained*](https://www.youtube.com/results?search_query=techworld+with+nana+helm+explained) | — |
| M7 | [HashiCorp: Terraform Get Started – AWS](https://developer.hashicorp.com/terraform/tutorials/aws-get-started) (run it against Floci) | — |
| M7 | [GitHub Actions quickstart](https://docs.github.com/en/actions/writing-workflows/quickstart) | — |

Resources were checked in December 2026. Free tiers and certificate offers can change.

## Milestones

`docs/architecture.md` is updated at the end of every milestone as a living build log.

### M0: Environment (~4h)
- **Build:** `docker-compose.yml` with `postgres`, `rabbitmq:4-management`, `redis:7` and `floci`. Scaffold a NestJS monorepo (`nest new hireflow`, then `nest g app api-gateway`).
- **Done when:**
  - [ ] `docker compose up -d` starts all 4 containers healthy.
  - [ ] `aws s3 ls` works against Floci; the RabbitMQ UI opens at `localhost:15672`; `redis-cli ping` → `PONG`.
  - [ ] `kind create cluster` + `kubectl get nodes` → `Ready`.

### M1: AWS fundamentals with Floci, CLI only (~15h)
- **Build** `infra/bootstrap.sh`, using only the AWS CLI:
  - S3 bucket `hireflow-cvs`: upload, list, presigned URL, download with `curl`.
  - SQS queue `cv-uploaded` + a DLQ with a redrive policy; experiment with the visibility timeout.
  - SNS topic `application-events` fanned out to two SQS queues.
  - DynamoDB table `notifications` (PK `userId`, SK `createdAt`).
  - Secrets Manager secret `hireflow/db`.
  - Notes on IAM users/roles/policies and STS (concepts only; an emulator doesn't enforce them like AWS does).
- **Done when:**
  - [ ] `infra/bootstrap.sh` recreates every resource on a fresh Floci.
  - [ ] `docs/aws-notes.md` has one paragraph per service: what it is and when to use it.

### M2: NestJS microservices core (~20h)
- **Build:**
  - `api-gateway` (HTTP + Swagger), `auth-service` (register/login, bcrypt, JWT), `jobs-service` (CRUD, Postgres via Prisma or TypeORM), connected with the **NestJS TCP transport**.
  - `libs/common`: shared DTOs, an RPC→HTTP exception filter, a logger.
  - `/health` on every service (`@nestjs/terminus`); a multi-stage Dockerfile per app.
  - `docs/decisions.md` #1: Spring Cloud (Eureka, Gateway, Config Server) vs NestJS on Kubernetes (Service DNS, Ingress, ConfigMaps).
- **Done when:**
  - [ ] Register → login → create job → list jobs works through the gateway.
  - [ ] Stopping `jobs-service` gives a clean `503` from the gateway, not a hang.
  - [ ] `docker compose up --build` runs the whole stack from scratch.

### M3: RabbitMQ, event-driven (~15h)
- **Build:**
  - `applications-service` publishes `application.submitted` to topic exchange `hireflow.events`; `notification-service` consumes via a queue bound to `application.*`.
  - Manual ack, prefetch, 3 delayed retries, then a dead-letter queue.
  - An idempotent consumer (processed message IDs are stored, so redelivery doesn't notify twice).
  - At least one gateway↔service RPC moved from TCP to the RabbitMQ transport, with the trade-off documented.
- **Done when:**
  - [ ] Applying returns immediately; the notification arrives asynchronously.
  - [ ] With `notification-service` stopped, 5 applications are processed after a restart, none lost.
  - [ ] A malformed message lands in the DLQ after 3 retries.

### M4: Redis (~12h)
- **Build:**
  - Cache-aside on `GET /jobs` and `GET /jobs/:id` (TTL + invalidation on writes).
  - Rate limiting at the gateway (`@nestjs/throttler` with Redis storage).
  - A JWT denylist on logout (token `jti` stored until it expires).
  - A distributed lock (`SET NX PX`) preventing duplicate applications across replicas.
  - `docs/decisions.md`: Redis pub/sub vs RabbitMQ vs SQS.
- **Done when:**
  - [ ] Repeat `GET /jobs` calls are served from cache.
  - [ ] The 6th login attempt within a minute returns `429`.
  - [ ] A logged-out token returns `401`.
  - [ ] 2 concurrent apply requests create exactly 1 application.

### M5: AWS inside the app (~20h)
- **Build** (AWS SDK v3, endpoint from env):
  - CV upload through an **S3 presigned PUT URL** (the file never passes through the API; `forcePathStyle: true` for Floci).
  - S3 event → SQS `cv-uploaded` → **Lambda** `cv-parser` extracts text + skill keywords and publishes the result.
  - DynamoDB notification feed behind `GET /notifications`.
  - Services load DB credentials from **Secrets Manager** at startup.
  - Lambda logs in **CloudWatch Logs**.
  - *Optional:* replace custom JWT with **Cognito** user pools.
- **Done when:**
  - [ ] Uploading a PDF CV results in `parsedSkills: [...]` on the application within seconds.
  - [ ] Lambda logs are visible via `aws logs tail`.
  - [ ] No DB password in any service `.env`.

### M6: Kubernetes on kind (~20h)
- **Build** (plain YAML in `k8s/`):
  - Namespace, Deployments (2 replicas for stateless services), ClusterIP Services with DNS-based discovery.
  - ConfigMaps, Secrets, liveness/readiness probes, resource requests/limits.
  - ingress-nginx exposing the gateway at `http://localhost/`.
  - RabbitMQ, Redis and Postgres as StatefulSets with PVCs (official images).
  - Floci stays outside the cluster, reached at `http://host.docker.internal:4566`.
  - An HPA on the gateway (with metrics-server); practice rollout + rollback.
- **Done when:**
  - [ ] The full M5 flow works through the Ingress.
  - [ ] Deleting a pod causes no user-visible error.
  - [ ] The HPA scales the gateway up under load and back down.
  - [ ] A rollout and rollback are documented in `docs/k8s-notes.md`.

### M7: Helm, Terraform, CI, observability (~12h)
- **Build:**
  - One Helm chart (`charts/hireflow`) for all services.
  - Terraform (`infra/terraform/`) replaces `bootstrap.sh`, with the AWS provider endpoints pointing at Floci.
  - GitHub Actions: lint + tests, Docker builds, and an e2e job that runs kind + Floci, `helm install`s and runs a smoke test.
  - A correlation ID propagated across HTTP, RPC and RabbitMQ headers; JSON logs (`nestjs-pino`).
- **Done when:**
  - [ ] `terraform apply` / `destroy` work on a fresh Floci.
  - [ ] `helm upgrade --install` deploys everything on a fresh cluster.
  - [ ] CI is green, including the e2e job.
  - [ ] One request can be followed across services by its correlation ID.

### M8: Polish (~8h)
- **Build:** an optional thin Next.js UI (jobs, apply with CV upload, notifications), the final architecture diagram, a one-command setup in the README, a finished `docs/architecture.md` and `docs/decisions.md`, and a short demo video.
- **Done when:**
  - [ ] A fresh clone + the README steps runs the app.
  - [ ] The demo video is linked in the README.

### Possible extensions
- Deploy the Helm chart to Floci's emulated **EKS** (real k3s behind the EKS API).
- **Prometheus + Grafana** dashboards (request rate, RabbitMQ queue depth).
- The **outbox pattern** in `applications-service` for guaranteed event delivery.
- A real AWS deployment.

## Contributing / following along

Issues and suggestions are welcome, especially better free resources or Floci compatibility notes. If you follow this roadmap in your own fork, a link back is appreciated.
