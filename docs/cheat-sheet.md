# HireFlow Cheat Sheet

A quick-reference companion to [ROADMAP.md](../ROADMAP.md): the steps of each milestone as checkboxes, the commands and ideas worth remembering, and the gotchas hit along the way. Use it to recheck something later, or to follow the project yourself.

> ROADMAP.md explains **what** and **why**. This file is the **how**, kept short. Each milestone's *Gotchas* section is filled in while building it.

---

## How this repo is worked on (branch per milestone)

Each milestone lives on its own branch, so the git history shows the project growing step by step.

```bash
# start a milestone (always from an up-to-date main)
git checkout main && git pull
git checkout -b M1

# ...work, commit often...
git add -A && git commit -m "feat(m1): bootstrap SQS queue with DLQ"
git push -u origin M1

# finish: every Definition-of-Done box ticked → open a PR M1 → main, merge it, then tag
git checkout main && git pull
git tag m1-done && git push origin m1-done
```

- **Commit messages:** `feat(m3): ...`, `fix(m4): ...`, `docs(m2): ...`, `chore: ...`
- **Before merging a milestone:** DoD ticked in ROADMAP, the `docs/architecture.md` log updated, this cheat sheet updated, README status table updated (⬜ → ✅).
- **To see the project at any stage:** `git checkout m3-done`

---

## Daily start / stop

```powershell
docker compose up -d          # start postgres, rabbitmq, redis, floci
docker compose ps             # check health
docker compose logs -f floci  # follow one service's logs
docker compose down           # stop (data kept in volumes)
docker compose down -v        # stop AND wipe data (fresh start)
```

AWS env vars for Floci (put them in your shell profile so you don't retype them):
```powershell
# PowerShell
$env:AWS_ENDPOINT_URL="http://localhost:4566"; $env:AWS_DEFAULT_REGION="us-east-1"; $env:AWS_ACCESS_KEY_ID="test"; $env:AWS_SECRET_ACCESS_KEY="test"
```
```bash
# bash / zsh
export AWS_ENDPOINT_URL=http://localhost:4566 AWS_DEFAULT_REGION=us-east-1 AWS_ACCESS_KEY_ID=test AWS_SECRET_ACCESS_KEY=test
```

| What | URL / port | Login |
|---|---|---|
| Floci (AWS) API | `http://localhost:4566` | `test` / `test` |
| Floci web console | `http://localhost:4566/_floci/ui` | — |
| RabbitMQ management UI | `http://localhost:15672` | `guest` / `guest` |
| RabbitMQ AMQP | `localhost:5672` | `guest` / `guest` |
| Redis | `localhost:6379` | — |
| Postgres | `localhost:5432` | `hireflow` / `hireflow` |

---

## M0: Environment

**Steps**
- [ ] WSL2 (Windows only): `wsl --install` in an admin PowerShell, then reboot
- [ ] Docker Desktop: `winget install Docker.DockerDesktop`, WSL2 engine on; `docker run hello-world` works
- [ ] pnpm: `corepack enable` (fallback: `npm i -g pnpm`)
- [ ] Nest CLI: `npm i -g @nestjs/cli`
- [ ] CLIs: `winget install Amazon.AWSCLI Kubernetes.kubectl Kubernetes.kind Helm.Helm`, **then reopen the terminal**
- [ ] `docker-compose.yml` with postgres, rabbitmq, redis, floci, then `docker compose up -d`
- [ ] Monorepo: `nest new hireflow --directory . --package-manager pnpm --skip-git`, then `nest g app api-gateway`
- [ ] Checks: `aws s3 mb s3://hello-floci && aws s3 ls`, `docker compose exec redis redis-cli ping`, RabbitMQ UI opens, `kind create cluster` → `kubectl get nodes` shows `Ready`

**Remember**
- Floci needs the Docker socket mounted (`/var/run/docker.sock`) because Lambda, EKS, RDS and ElastiCache run as real containers.
- `FLOCI_STORAGE_MODE=hybrid` keeps your AWS resources after a restart; the default (`memory`) loses them.
- `nest g app <name>` turns a standard Nest project into a **monorepo**: `apps/*` for services, `libs/*` for shared code, one `nest-cli.json`.
- Run one app: `pnpm start:dev api-gateway`

**Gotchas**
- `kubectl get nodes` right after `kind create cluster` shows **`NotReady`**. Wait 30–60 s for the network plugin (CNI) to start, then it turns `Ready`.
- After `kind delete cluster`, kubectl errors with `localhost:8080 ... actively refused`. That's expected: there's no cluster or context left to talk to.
- Nest CLI v12 projects are **ESM-only**: relative imports need `.js` (`import { X } from './x.js'`), use `import.meta.dirname` instead of `__dirname`, and tests use Vitest (`vi.fn()`, not `jest.fn()`).
- On Windows PowerShell 5.1, `pnpm` output can appear wrapped in a red `NativeCommandError`. If the command itself says success, ignore it.
- New CLIs installed with winget only work in a **new** terminal (VS Code included).
- `$env:AWS_...` variables only last for the current PowerShell window. To make them permanent, add them to `$PROFILE` (`notepad $PROFILE`).

---

## M1: AWS fundamentals (CLI only)

**Steps**
- [ ] S3 bucket + upload + presigned URL
- [ ] SQS queue + DLQ with a redrive policy
- [ ] SNS topic fanned out to 2 SQS queues
- [ ] DynamoDB `notifications` table
- [ ] Secrets Manager secret `hireflow/db`
- [ ] Everything scripted in `infra/bootstrap.sh`; `docs/aws-notes.md` written

**Commands**
```bash
# S3
aws s3 mb s3://hireflow-cvs
aws s3 cp cv.pdf s3://hireflow-cvs/cv.pdf
aws s3 ls s3://hireflow-cvs
aws s3 presign s3://hireflow-cvs/cv.pdf --expires-in 300      # then: curl "<url>" -o out.pdf

# SQS (+ dead-letter queue after 3 failed receives)
aws sqs create-queue --queue-name cv-uploaded-dlq
aws sqs create-queue --queue-name cv-uploaded
aws sqs get-queue-attributes --queue-url <dlq-url> --attribute-names QueueArn
aws sqs set-queue-attributes --queue-url <queue-url> \
  --attributes '{"RedrivePolicy":"{\"deadLetterTargetArn\":\"<dlq-arn>\",\"maxReceiveCount\":\"3\"}"}'
aws sqs send-message --queue-url <queue-url> --message-body '{"key":"cv.pdf"}'
aws sqs receive-message --queue-url <queue-url>
aws sqs delete-message --queue-url <queue-url> --receipt-handle <handle>

# SNS fan-out
aws sns create-topic --name application-events
aws sns subscribe --topic-arn <topic-arn> --protocol sqs --notification-endpoint <queue-arn>
aws sns publish --topic-arn <topic-arn> --message '{"event":"application.submitted"}'

# DynamoDB
aws dynamodb create-table --table-name notifications \
  --attribute-definitions AttributeName=userId,AttributeType=S AttributeName=createdAt,AttributeType=S \
  --key-schema AttributeName=userId,KeyType=HASH AttributeName=createdAt,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST
aws dynamodb put-item --table-name notifications --item '{"userId":{"S":"u1"},"createdAt":{"S":"2026-12-01T10:00:00Z"},"text":{"S":"hi"}}'
aws dynamodb query --table-name notifications --key-condition-expression "userId = :u" \
  --expression-attribute-values '{":u":{"S":"u1"}}'

# Secrets Manager
aws secretsmanager create-secret --name hireflow/db --secret-string '{"username":"hireflow","password":"hireflow"}'
aws secretsmanager get-secret-value --secret-id hireflow/db
```

**Remember**
- **S3** = object storage. **SQS** = a queue (one consumer group pulls messages). **SNS** = pub/sub (pushes a copy to every subscriber). **SNS → many SQS** = fan-out.
- **Visibility timeout:** a received SQS message is hidden, not deleted. If you don't `delete-message` in time, it comes back. After `maxReceiveCount` attempts it moves to the DLQ.
- **DynamoDB:** design around your queries. Partition key (`HASH`) + sort key (`RANGE`); `query` needs the partition key, `scan` reads everything (avoid it).
- **IAM:** users/roles have policies (JSON: Effect, Action, Resource). Services assume **roles**, never long-lived keys. STS issues temporary credentials.
- PowerShell quoting of JSON is painful. Run these in **Git Bash** or put the JSON in a file (`file://policy.json`).

**Gotchas**
- _fill in while doing M1_

---

## M2: NestJS microservices core

**Steps**
- [ ] `nest g app auth-service`, `nest g app jobs-service`; `nest g lib common`
- [ ] Services listen with the TCP transport; the gateway calls them with `ClientProxy`
- [ ] Postgres via Prisma or TypeORM in `jobs-service`
- [ ] DTO validation, RPC→HTTP exception filter, `/health` (terminus), Swagger on the gateway
- [ ] Dockerfile per app + added to compose
- [ ] `docs/decisions.md` #1: Eureka/Spring Cloud vs Kubernetes DNS

**Code**
```ts
// jobs-service/main.ts — a microservice listening on TCP
const app = await NestFactory.createMicroservice<MicroserviceOptions>(JobsModule, {
  transport: Transport.TCP,
  options: { host: '0.0.0.0', port: 4002 },
});
await app.listen();

// jobs.controller.ts
@MessagePattern('jobs.findAll')
findAll(@Payload() query: ListJobsDto) { return this.jobs.findAll(query); }

// api-gateway: register the client
ClientsModule.register([{ name: 'JOBS', transport: Transport.TCP,
  options: { host: process.env.JOBS_HOST ?? 'localhost', port: 4002 } }]);

// api-gateway: call it (send = request/response, emit = fire-and-forget event)
constructor(@Inject('JOBS') private jobs: ClientProxy) {}
@Get('jobs') list(@Query() q) { return this.jobs.send('jobs.findAll', q).pipe(timeout(3000)); }
```

**Remember**
- `send()` + `@MessagePattern` = request/response. `emit()` + `@EventPattern` = event, no reply.
- Always put a `timeout()` on `send()`, or a dead service hangs the gateway.
- Service hosts come from **env vars** (`JOBS_HOST`): `localhost` locally, the compose service name in Docker, the Kubernetes Service name in M6. That's the service discovery, and it replaces Eureka.
- Throw `RpcException` in services; the gateway maps it to an HTTP status.

**Gotchas**
- _fill in while doing M2_

---

## M3: RabbitMQ

**Steps**
- [ ] RabbitMQ tutorials 1–5 in plain Node (`amqplib`)
- [ ] `applications-service` + `notification-service`
- [ ] Topic exchange `hireflow.events`, queue bound to `application.*`
- [ ] Manual ack + prefetch + retries + DLQ
- [ ] Idempotent consumer
- [ ] One RPC moved to the RabbitMQ transport

**Code**
```ts
// publish (amqplib)
await ch.assertExchange('hireflow.events', 'topic', { durable: true });
ch.publish('hireflow.events', 'application.submitted', Buffer.from(JSON.stringify(evt)),
  { persistent: true, messageId: evt.id, contentType: 'application/json' });

// consume with a dead-letter exchange
await ch.assertExchange('hireflow.dlx', 'fanout', { durable: true });
await ch.assertQueue('notifications.dlq', { durable: true });
await ch.bindQueue('notifications.dlq', 'hireflow.dlx', '');
await ch.assertQueue('notifications.application', {
  durable: true, arguments: { 'x-dead-letter-exchange': 'hireflow.dlx' },
});
await ch.bindQueue('notifications.application', 'hireflow.events', 'application.*');
ch.prefetch(10);
ch.consume('notifications.application', async (msg) => {
  try { await handle(msg); ch.ack(msg); }
  catch { ch.nack(msg, false, false); }   // requeue=false → goes to the DLQ
});
```
NestJS RMQ transport: `transport: Transport.RMQ, options: { urls: [...], queue: '...', noAck: false, queueOptions: { durable: true } }`, then `context.getChannelRef().ack(context.getMessage())` in the handler.

**Remember**
- **Exchange types:** direct (exact key), topic (`*` = one word, `#` = zero or more), fanout (everyone), headers.
- **durable queue + persistent message** = survives a broker restart.
- **ack** only after the work is done. **prefetch** limits in-flight messages per consumer.
- Delivery is **at-least-once**, so consumers must be idempotent (store processed `messageId`s).
- Retries with delay: a retry queue with `x-message-ttl` that dead-letters back to the main queue, plus a retry-count header (`x-death`).
- RabbitMQ vs SQS: RabbitMQ has routing (exchanges) and push delivery; SQS is managed and pull-based with simpler semantics.

**Gotchas**
- _fill in while doing M3_

---

## M4: Redis

**Steps**
- [ ] Cache-aside on job reads + invalidation on writes
- [ ] Rate limiting (throttler + Redis storage)
- [ ] JWT denylist on logout
- [ ] Distributed lock against double-apply
- [ ] `docs/decisions.md`: Redis pub/sub vs RabbitMQ vs SQS

**Commands / code**
```bash
docker compose exec redis redis-cli
> KEYS jobs:*          # dev only, never in prod (use SCAN)
> TTL jobs:list
> MONITOR              # watch every command live
```
```ts
// cache-aside (ioredis)
const cached = await redis.get(`jobs:${id}`);
if (cached) return JSON.parse(cached);
const job = await repo.findOne(id);
await redis.set(`jobs:${id}`, JSON.stringify(job), 'EX', 60);
return job;
// on update/delete: await redis.del(`jobs:${id}`, 'jobs:list');

// distributed lock
const ok = await redis.set(`lock:apply:${userId}:${jobId}`, token, 'PX', 5000, 'NX');
if (!ok) throw new ConflictException('Already applying');
// release only if it's still your lock (check-and-delete in a Lua script)

// JWT denylist
await redis.set(`deny:${jti}`, '1', 'EXAT', payload.exp);
```

**Remember**
- **Cache-aside:** read cache → miss → read DB → write cache with a TTL. Invalidate on writes. A TTL alone means stale data for up to TTL seconds.
- **Data types:** string, hash, list, set, sorted set (leaderboards, rate windows), stream.
- **`SET NX PX`** = an atomic lock with auto-expiry; release with check-and-delete.
- **Redis pub/sub is fire-and-forget**: offline subscribers miss messages. Use RabbitMQ/SQS (or Redis Streams) when delivery matters.

**Gotchas**
- _fill in while doing M4_

---

## M5: AWS inside the app

**Steps**
- [ ] Presigned S3 upload endpoint
- [ ] S3 event → SQS → Lambda `cv-parser` → result event
- [ ] DynamoDB notification feed
- [ ] DB creds from Secrets Manager
- [ ] Lambda logs in CloudWatch
- [ ] (optional) Cognito

**Code / commands**
```ts
// shared AWS client config: endpoint only set locally → same code works on real AWS
const aws = {
  region: process.env.AWS_REGION ?? 'us-east-1',
  ...(process.env.AWS_ENDPOINT_URL && { endpoint: process.env.AWS_ENDPOINT_URL }),
};
const s3 = new S3Client({ ...aws, forcePathStyle: true });   // path style needed for Floci

// presigned upload URL
import { getSignedUrl } from '@aws-sdk/s3-request-presigner';
const url = await getSignedUrl(s3, new PutObjectCommand({
  Bucket: 'hireflow-cvs', Key: `cvs/${applicationId}.pdf`, ContentType: 'application/pdf',
}), { expiresIn: 300 });
```
```bash
# package + deploy the Lambda
zip -r cv-parser.zip index.js node_modules
aws lambda create-function --function-name cv-parser --runtime nodejs22.x \
  --handler index.handler --zip-file fileb://cv-parser.zip \
  --role arn:aws:iam::000000000000:role/lambda-role
aws lambda create-event-source-mapping --function-name cv-parser --event-source-arn <cv-uploaded-queue-arn>

# S3 → SQS notification
aws s3api put-bucket-notification-configuration --bucket hireflow-cvs \
  --notification-configuration '{"QueueConfigurations":[{"QueueArn":"<queue-arn>","Events":["s3:ObjectCreated:*"]}]}'

# logs
aws logs tail /aws/lambda/cv-parser --follow
```

**Remember**
- **Presigned URL:** the client uploads straight to S3, so the API never streams big files. The URL expires.
- **Lambda + SQS:** Lambda polls the queue for you (event source mapping); if the handler throws, the message is retried and then sent to the DLQ.
- Never hardcode the endpoint. Only `AWS_ENDPOINT_URL` differs between Floci and real AWS.
- The Lambda runtime must exist in Floci's supported list; check the Floci README if `create-function` fails.

**Gotchas**
- _fill in while doing M5_

---

## M6: Kubernetes (kind)

**Steps**
- [ ] `kind create cluster --name hireflow --config k8s/kind-config.yaml` (with ingress port mappings)
- [ ] Build images + `kind load docker-image`
- [ ] Namespace, Deployments, Services, ConfigMaps, Secrets
- [ ] Probes + resources
- [ ] ingress-nginx + Ingress
- [ ] Postgres/RabbitMQ/Redis StatefulSets
- [ ] metrics-server + HPA
- [ ] Rollout + rollback practiced

**Commands**
```bash
kind load docker-image hireflow/api-gateway:dev --name hireflow
kubectl apply -f k8s/ -n hireflow
kubectl config set-context --current --namespace=hireflow   # stop typing -n

kubectl get pods,svc,ingress            # overview
kubectl describe pod <pod>              # why is it not starting? (Events at the bottom)
kubectl logs -f deploy/api-gateway      # logs
kubectl exec -it <pod> -- sh            # shell inside
kubectl port-forward svc/jobs-service 4002:4002

kubectl set image deploy/api-gateway api-gateway=hireflow/api-gateway:v2
kubectl rollout status deploy/api-gateway
kubectl rollout undo deploy/api-gateway
kubectl get hpa -w                      # watch autoscaling
```

**Remember**
- **Pod** = one or more containers. **Deployment** = keeps N pods running and does rolling updates. **Service** = a stable name + load balancing in front of pods (`jobs-service.hireflow.svc.cluster.local`). **Ingress** = HTTP entry from outside.
- **ConfigMap** = config, **Secret** = base64-encoded config (*not* encrypted by default).
- **readinessProbe** decides whether traffic is sent; **livenessProbe** decides whether to restart.
- **requests** are used for scheduling, **limits** cap the container. The HPA needs `requests.cpu` set.
- **StatefulSet** = stable identity + its own volume per pod (databases, brokers).
- `imagePullPolicy: IfNotPresent` with kind-loaded images, or k8s tries to pull from Docker Hub.
- Pods reach Floci on the host at `host.docker.internal:4566`.

**Gotchas**
- _fill in while doing M6_

---

## M7: Helm, Terraform, CI

**Steps**
- [ ] `helm create charts/hireflow` → templates + `values.yaml` per service
- [ ] Terraform for all AWS resources (against Floci)
- [ ] GitHub Actions: lint, test, build, kind e2e
- [ ] Correlation ID + JSON logs

**Commands / config**
```bash
helm lint charts/hireflow
helm template charts/hireflow | less            # see the rendered YAML
helm upgrade --install hireflow charts/hireflow -n hireflow --create-namespace
helm rollback hireflow 1
```
```hcl
# infra/terraform/provider.tf — AWS provider pointed at Floci
provider "aws" {
  region                      = "us-east-1"
  access_key                  = "test"
  secret_key                  = "test"
  skip_credentials_validation = true
  skip_requesting_account_id  = true
  s3_use_path_style           = true
  endpoints {
    s3 = "http://localhost:4566"
    sqs = "http://localhost:4566"
    sns = "http://localhost:4566"
    dynamodb = "http://localhost:4566"
    lambda = "http://localhost:4566"
    secretsmanager = "http://localhost:4566"
    iam = "http://localhost:4566"
  }
}
```
```bash
terraform init && terraform plan && terraform apply
terraform destroy
```
GitHub Actions kind setup: use the `helm/kind-action` action, then `kind load` + `helm install` + a smoke-test script.

**Remember**
- Helm chart = templated Kubernetes YAML + `values.yaml`. A **release** is one installed copy; `upgrade --install` is idempotent.
- Terraform: **plan** shows the diff, **apply** makes it real, **state** tracks what exists. Never commit `*.tfstate`.
- Correlation ID: create it at the gateway (`x-correlation-id`), pass it in RPC payload/metadata and AMQP headers, log it everywhere.

**Gotchas**
- _fill in while doing M7_

---

## M8: Polish

**Steps**
- [ ] (optional) Next.js UI
- [ ] Architecture diagram in `docs/`
- [ ] One-command setup in README, tested from a fresh clone
- [ ] `docs/architecture.md` + `docs/decisions.md` finished
- [ ] Demo video linked in README

**Gotchas**
- _fill in while doing M8_
