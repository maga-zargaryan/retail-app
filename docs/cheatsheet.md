# Cheat sheet

The whole project on one page. Details are in the other documents.

## 1. AWS services and how they connect

```mermaid
flowchart LR
  user([Browser]) -->|HTTPS| r53[Route53]
  r53 --> waf[WAF<br/>prod] --> alb[ALB<br/>ACM cert]
  alb --> ui
  subgraph ecs[ECS Fargate · ARM64 · Service Connect]
    ui --> catalog & cart & checkout & orders
    checkout --> orders
  end
  catalog --> mysql[(RDS MySQL)]
  cart --> ddb[(DynamoDB)]
  checkout --> valkey[(ElastiCache Valkey)]
  orders --> pg[(RDS Postgres)]
  orders --> sqs[[SQS + DLQ]]
  ecr[ECR] -.images.-> ecs
  sm[Secrets Manager] -.DB passwords.-> ecs
  kms[KMS] -.encrypts.-> mysql & pg & valkey & ddb & sqs
  ecs -.logs/metrics.-> cw[CloudWatch] -.alarms.-> sns[SNS email]
```

### What each AWS service is for

| Service | For |
|---|---|
| ECS Fargate | Runs the 5 containers (no servers) |
| Service Connect / Cloud Map | Services call each other by name |
| ALB + ACM | Public HTTPS entry + TLS certificate |
| WAF | Blocks attacks (prod) |
| Route53 | `dev.shop…` → ALB |
| RDS MySQL / Postgres | catalog / orders data |
| ElastiCache Valkey | checkout state |
| DynamoDB | carts |
| SQS (+DLQ) | order events |
| Secrets Manager | DB passwords (made by RDS) |
| KMS | Encryption keys |
| ECR | Image registry |
| VPC endpoints | AWS access without internet |
| CloudWatch + SNS | Logs, alarms, email alerts |
| S3 | Terraform state, prod plans, ALB logs |
| SSM Parameter Store | Values passed between repos |
| IAM + OIDC | CI and app identities, no keys |
| Budgets | Cost alerts |

## 2. How the four repositories talk to each other

```mermaid
flowchart LR
  boot[retail-bootstrap<br/>applied locally]
  plat[retail-platform-infra]
  app[retail-app]
  infra[retail-infra]
  ssm[(SSM Parameter Store<br/>/retail-store/...)]
  s3[(S3 state bucket)]
  ecr[(ECR)]

  boot -->|creates CI roles, envs, secrets| plat & app & infra
  boot -->|zone id, boundary| ssm
  plat -->|vpc, subnets, kms, cert, ecr urls| ssm
  ssm -->|reads| plat
  ssm -->|reads| infra
  plat -->|creates repos| ecr
  app -->|release.yml pushes images| ecr
  ecr -->|image:version| infra
  app -. PR bumps service_versions .-> infra
  plat & infra -->|own state key| s3
```

They never read each other's Terraform state. The only links are **SSM parameters**
(values), **ECR** (images) and **IAM roles** (who may deploy), all created by bootstrap.

```mermaid
sequenceDiagram
  participant B as bootstrap
  participant P as platform-infra
  participant A as app
  participant I as infra
  B->>B: roles, state bucket, zone (once)
  P->>P: deploy shared + dev
  P-->>A: ECR repositories exist
  A->>A: tag svc/v1.0.0 → image to ECR
  P-->>I: SSM: VPC, subnets, KMS, cert
  I->>I: deploy dev → smoke test
  Note over B,I: teardown in reverse: infra → platform dev → platform shared
```

## 3. Pipelines in short

| Repo | On pull request | On merge to `main` | On tag | Manual |
|---|---|---|---|---|
| retail-app | test → build ARM64 image → Trivy → `ci` | same checks | `release.yml`: build → Trivy → push to ECR | – |
| retail-platform-infra | fmt · validate · tflint · Trivy · **plan** (read-only role) → `ci` | `deploy.yml`: shared → dev → (prod plan → approve → apply) | – | `destroy.yml` |
| retail-infra | same as platform | `deploy.yml`: dev + smoke test → (prod plan → approve → apply + smoke) | – | `destroy.yml` |
| retail-bootstrap | fmt · validate · tflint · Trivy → `ci` | – (applied locally by admin) | – | – |

Every job: OIDC login (no keys) · actions pinned by SHA · minimal permissions ·
`concurrency` (no two applies at once) · one required check `ci` per repo.

### From code to production

```mermaid
flowchart LR
  pr[PR] --> ci[ci.yml<br/>test · build · Trivy] --> main[merge]
  main --> tag[tag svc/vX.Y.Z] --> rel[release.yml<br/>push to ECR<br/>SBOM · provenance]
  rel --> bump[PR: service_versions] --> plan[plan<br/>read-only role]
  plan --> dev[apply dev<br/>+ smoke test] --> pplan[prod plan<br/>saved to S3] --> ok{{approval}} --> prod[apply prod]
```

### Versions and tags

```mermaid
flowchart LR
  t["git tag cart/v1.1.0"] --> r[release.yml] --> e["ECR retail-store/cart:1.1.0<br/>immutable"]
  e --> d["dev tfvars<br/>cart = 1.1.0"] --> p["prod tfvars<br/>cart = 1.1.0"]
```

- One tag per service: `<service>/vX.Y.Z` (semantic versioning) → other services untouched.
- ECR tag can't be overwritten; an existing version is refused.
- Running version = the line in `service_versions` (git is the source of truth).
- Rollback = change the line back.

## 4. Network (no NAT)

```mermaid
flowchart TB
  igw[Internet gateway] --> pub[public subnets: ALB]
  pub --> app[app subnets: ECS tasks]
  app --> db[db subnets: RDS, Valkey]
  app --> vpce[VPC endpoints<br/>ECR · logs · secrets · SSM · ECS · SQS]
  app --> gw[gateway endpoints<br/>S3 · DynamoDB]
  app -. no route .-x internet((Internet))
```

## 5. Who can do what (IAM)

```mermaid
flowchart LR
  gha[GitHub job] -->|OIDC| planr[plan role<br/>read-only]
  gha -->|OIDC| apply[apply role<br/>scoped write]
  gha -->|OIDC, tags only| rel[release role<br/>ECR push only]
  apply -->|creates, with boundary| exec[execution role<br/>own image · logs · secret]
  apply -->|creates, with boundary| task[task role<br/>cart: its table · orders: its queue]
```

## 6. Methods used

### Security scanning (shift left: every layer, every change)

```mermaid
flowchart LR
  code[code / deps] --> dep[Dependabot<br/>weekly updates] 
  code --> gha[GitHub vulnerability alerts]
  img[image build] --> t1[Trivy image scan<br/>CI: fail on fixable HIGH/CRITICAL]
  t1 --> t2[Trivy again<br/>at release] --> ecrscan[ECR scan on push] --> sbom[SBOM + provenance<br/>attached to image]
  tf[Terraform] --> lint[tflint] --> t3[Trivy config scan<br/>IaC misconfigurations]
```

| Method | Tool | Where |
|---|---|---|
| Dependency (SCA) scan | Trivy (image), Dependabot, GitHub alerts | app CI, release, weekly |
| OS package scan | Trivy, ECR basic scan | image build, push |
| IaC scan | Trivy `config`, tflint | every infra PR |
| Supply chain | SBOM (SPDX), SLSA provenance, SHA-pinned actions, immutable tags | release |
| Accepted risk | `.trivyignore` with reason + expiry date | app repo |

### Deployment strategies

| Strategy | How it is used here |
|---|---|
| **Rolling update** | ECS starts new tasks, waits for health checks, then stops old ones (zero downtime) |
| **Automatic rollback** | ECS deployment circuit breaker: a version that never gets healthy is rolled back |
| **Immutable artifacts** | One image per `service/vX.Y.Z`, ECR tags can't be overwritten |
| **GitOps-style pinning** | Versions live in `service_versions` in git; a PR is the deploy |
| **Progressive promotion** | dev first (auto) → prod (approval) with the same change |
| **Plan-then-apply** | Prod applies the exact saved, reviewed plan |
| **Ephemeral environments** | Create → test → destroy; nothing runs between tests |
| **Health-gated deploys** | `wait_for_steady_state` + smoke test after every apply |

```mermaid
flowchart LR
  v1[tasks v1 running] --> start[start v2 tasks] --> hc{v2 healthy?}
  hc -->|yes| drain[ALB drains v1 → stop v1] --> done[v2 live]
  hc -->|no, circuit breaker| rb[roll back to v1] --> fail[apply fails, alert]
```

### Testing

| Level | What |
|---|---|
| Unit | Maven / Go / Yarn tests in CI per changed service |
| Static | fmt, validate, tflint, Trivy on every PR |
| Plan review | Terraform plan in the PR summary, read-only role |
| Smoke | `/` and `/catalog` through the public URL after each deploy |
| End to end | Browse → cart → checkout → order → SQS event (manual, see Operations) |

## 7. What was done, in order

| # | Step | Result |
|---|---|---|
| 1 | Analysed the AWS sample app (5 services, in-memory by default) | Chose ECS Fargate + managed data stores |
| 2 | **retail-bootstrap**: state bucket, OIDC roles per repo × env, permissions boundary, Route53 zone **imported** (`prevent_destroy`), GitHub repos/environments/branch protection as code | Applied locally; stays forever |
| 3 | **retail-platform-infra**: ECR (immutable), VPC without NAT + endpoints, KMS, ACM, SSM contract | Deployed, verified, destroyed |
| 4 | **retail-app**: removed upstream tooling, CI per changed service, tag-based releases, fixed CVEs found by Trivy | 5 images released (ARM64, SBOM, provenance) |
| 5 | **retail-infra**: ECS services, RDS ×2, Valkey, DynamoDB, SQS, ALB, WAF, DNS, alarms | Dev tested end to end: browse → cart → checkout → order → SQS event |
| 6 | Fixed issues found in tests (see [Troubleshooting](troubleshooting.md)) | Service start order, service-linked roles, tag limits |
| 7 | Everything destroyed after each test; audit shows nothing left | Only bootstrap + zone remain (~$0) |

## 8. Likely questions

| Question | Short answer |
|---|---|
| Why Fargate, not EKS? | 5 small services; no nodes to patch, no control-plane fee, native ALB/IAM/secrets integration |
| How do services find each other? | ECS Service Connect: `http://catalog:8080`, Envoy sidecar, Cloud Map namespace |
| Why no NAT gateway? | Tasks only call AWS APIs → VPC endpoints. No internet egress = safer and cheaper |
| Where are DB passwords? | Generated by RDS in Secrets Manager; ECS injects them; never in code or Terraform state |
| How does CI log in to AWS? | GitHub OIDC → short-lived role per repo + environment; no access keys |
| What stops a pipeline escalating privileges? | Permissions boundary on every created role + name prefixes + scoped deploy policies |
| How do layers share values? | SSM Parameter Store contract; no remote state between repos |
| How is prod protected? | `PRODUCTION_ENABLED` flag, saved plan in private S3, manual approval, apply that exact plan |
| How do you release one service? | Tag `cart/v1.1.0` → image in ECR → PR bumping `service_versions.cart` → dev → prod |
| Rollback? | Set the previous version (one line). Unhealthy deploys roll back automatically (circuit breaker) |
| Image security? | Trivy in CI and release, ECR scan on push, SBOM + provenance, immutable tags, non-root |
| Encryption? | KMS per environment for RDS, cache, DynamoDB, SQS, SNS, logs, secrets; TLS to ALB and Valkey |
| Why import the Route53 zone? | It already existed and is shared; importing with `prevent_destroy` means no destroy can delete it |
| Cost control? | Create → test → destroy; no NAT; ARM64; budget alerts; dev ≈ $0.4–0.5/h while up |
| Hardest problem? | Service Connect only knows services that exist when a task starts → create services in call order |
| How is the network locked down? | One security group per service/data store; only the calls in diagram 1 are open |
| What would you add for real prod? | `protect_data = true`, longer backups, multi-region DR, OpenTelemetry tracing, blue/green |
