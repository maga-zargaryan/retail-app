# Complete guide: Retail Store on AWS

One page that covers everything: what the app is, which AWS services it uses, the four repositories, the pipelines, how images are tagged, how a deployment works, how a change reaches prod, the security, and the tools. The questions at the end are the ones you are most likely to be asked.

---

## 1. The app in one picture

The shop has 5 microservices, each in a different language and each with its own database. That is the point of the project.

```mermaid
flowchart LR
  user([Browser]) -->|HTTPS| ui
  subgraph ECS Fargate
    ui["ui<br/>Java · Spring Boot"]
    catalog["catalog<br/>Go"]
    cart["cart<br/>Java · Spring Boot"]
    checkout["checkout<br/>Node.js · NestJS"]
    orders["orders<br/>Java · Spring Boot"]
  end
  ui --> catalog --> mysql[(RDS MySQL)]
  ui --> cart --> ddb[(DynamoDB)]
  ui --> checkout --> valkey[(ElastiCache Valkey)]
  ui --> orders
  checkout --> orders --> pg[(RDS Postgres)]
  orders -->|order event| sqs[[SQS + DLQ]]
```

| Service | Language | What it does | Stores data in |
|---|---|---|---|
| **ui** | Java 21, Spring Boot 4 | The website; calls the other 4 services | nothing |
| **catalog** | Go 1.26 | Product list, prices, images | RDS MySQL 8.4 |
| **cart** | Java 21, Spring Boot 4 | Shopping cart per customer | DynamoDB |
| **checkout** | Node.js 24, NestJS 12 | Address → delivery → payment steps | ElastiCache Valkey |
| **orders** | Java 21, Spring Boot 4 | Saves the order, sends an event | RDS Postgres 17 → SQS |

**One order, step by step** (the screenshots are in [proof/dev-1.1.0](proof/dev-1.1.0/README.md)):

```mermaid
sequenceDiagram
  actor U as User
  participant UI as ui
  participant CAT as catalog
  participant CART as cart
  participant CO as checkout
  participant ORD as orders
  U->>UI: open shop
  UI->>CAT: list products (MySQL)
  U->>UI: Add to Loadout
  UI->>CART: save item (DynamoDB)
  U->>UI: address, delivery, payment
  UI->>CO: keep checkout state (Valkey)
  U->>UI: Purchase
  CO->>ORD: create order
  ORD->>ORD: save in Postgres
  ORD-->>SQS: publish "order created"
  UI-->>U: Mission Authorized! + Order ID
```

The services find each other by name (`http://catalog:8080`, `http://cart:8080`, …) through **ECS Service Connect**. No IP addresses are hard-coded.

---

## 2. AWS services used

```mermaid
flowchart TB
  r53[Route53<br/>dev.shop.margarita.c-loud.am] --> alb
  acm[ACM certificate] -.TLS.-> alb
  waf[WAF<br/>prod only] -.protects.-> alb
  subgraph VPC["VPC 10.40.0.0/16 · 2 AZs · no NAT"]
    subgraph public[public subnets]
      alb[ALB · HTTPS TLS 1.3]
    end
    subgraph app[private app subnets]
      ecs[ECS Fargate ARM64<br/>5 services + Service Connect]
    end
    subgraph db[private db subnets]
      rds[(RDS MySQL + Postgres)]
      cache[(ElastiCache Valkey)]
    end
    vpce[VPC endpoints<br/>ECR · logs · secrets · SQS · SSM · KMS<br/>+ S3/DynamoDB gateways]
  end
  alb --> ecs --> rds & cache
  ecs --> vpce --> ecr[ECR images] & sm[Secrets Manager] & sqs[SQS] & ddb[DynamoDB] & cw[CloudWatch Logs]
  cw --> alarms[CloudWatch alarms] --> sns[SNS → email]
```

| Area | Service | Why it is here |
|---|---|---|
| **DNS & edge** | Route53 | `dev.shop…` / `shop…` point to the ALB (alias record). The zone is imported and never deleted |
| | ACM | Free TLS certificate, validated by DNS |
| | ALB | The only public entry point. HTTPS only, HTTP→HTTPS redirect, TLS 1.3 policy, access logs to S3 |
| | WAF | AWS managed rules + rate limit, in **prod** only |
| **Compute** | ECS Fargate | Runs the containers without servers to manage. **ARM64 (Graviton)**: about 20% cheaper |
| | Service Connect + Cloud Map | Service-to-service discovery by name |
| | Application Auto Scaling | Adds tasks when CPU > 70% (dev: 1→2 tasks) |
| **Images** | ECR | One repository per service, **immutable tags**, scan on push, KMS-encrypted |
| **Data** | RDS MySQL 8.4 | catalog |
| | RDS Postgres 17 | orders |
| | ElastiCache Valkey | checkout sessions, TLS in transit + encryption at rest |
| | DynamoDB | cart, KMS-encrypted, point-in-time recovery |
| | SQS + DLQ | order events; failed messages go to the dead-letter queue |
| **Network** | VPC | 3 subnet layers × 2 AZs. **No NAT gateway**: AWS is reached through VPC endpoints (cheaper and private) |
| | VPC Flow Logs | Network traffic log |
| **Security** | IAM + OIDC | GitHub Actions gets short-lived AWS credentials; no stored keys |
| | KMS | One key per environment, encrypts everything |
| | Secrets Manager | DB passwords, created and rotated by RDS, never in code |
| | SSM Parameter Store | The "contract" that passes values between layers |
| **Ops** | CloudWatch Logs / Container Insights | Logs and metrics for every service |
| | CloudWatch alarms → SNS | Email on 5xx errors, slow responses, unhealthy targets, high CPU/memory, DB problems, messages in the DLQ |
| | AWS Budgets | Cost alert |
| **State** | S3 | Terraform state (with S3 native locking) and saved prod plans |

---

## 3. The four repositories

Each layer has its own repository, its own pipeline and its own AWS role. A layer only **reads** what the layer below wrote into **SSM**.

```mermaid
flowchart TB
  boot["① retail-bootstrap<br/>applied by hand, once"] -->|SSM: zone id, boundary| plat
  plat["② retail-platform-infra<br/>shared: ECR · dev/prod: VPC, endpoints, KMS, cert"] -->|SSM: vpc, subnets, cert, kms| infra
  app["③ retail-app<br/>code → images in ECR"] -->|image retail-store/svc:X.Y.Z| infra
  infra["④ retail-infra<br/>ECS, ALB, databases, SQS, alarms"]
```

| Repo | Contains | Who applies it | When it changes |
|---|---|---|---|
| **retail-bootstrap** | State bucket, plan bucket, OIDC roles for every repo × environment, permissions boundary, budget, GitHub settings (environments, branch protection, variables, secrets) | You, locally (`terraform apply`) | Rarely |
| **retail-platform-infra** | `shared`: ECR. `dev`/`prod`: VPC, subnets, endpoints, flow logs, KMS, ACM | CI | Rarely |
| **retail-app** | Source of the 5 services, Dockerfiles, CI + release | CI | Often (features) |
| **retail-infra** | Everything that runs the app | CI | On each release |

**Why split it this way?** Each layer has a different blast radius and change speed. A bug in the app pipeline cannot delete the VPC, because its role is not allowed to.

---

## 4. Tools used along the way

| Stage | Tool | Used for |
|---|---|---|
| Code | Git + GitHub | 4 repos, PRs, branch protection, required check `ci` |
| Build | Maven (Java), Go, Yarn (Node) | Tests and builds |
| | Docker Buildx | ARM64 images |
| Test | JUnit + Testcontainers, Go test, Jest | Unit and integration tests |
| | Docker Compose | Run the whole shop locally |
| Security | **Trivy** | Image scan (CVEs), IaC scan (Terraform misconfigurations) |
| | SBOM + provenance | List of everything inside each image + proof of where it was built |
| | Dependabot | Weekly PRs for dependency updates |
| IaC | **Terraform 1.15** + AWS provider 6.x | All infrastructure |
| | tflint, `terraform fmt`, `validate` | Style and errors |
| CI/CD | **GitHub Actions** | All pipelines; actions pinned by commit SHA |
| | GitHub Environments | `development`, `production-plan`, `production` (approval), `release` |
| | OIDC | GitHub → AWS without access keys |
| Cloud | AWS CLI | Checks and audits |

---

## 5. Pipelines

### 5.1 App repo (`retail-app`)

```mermaid
flowchart LR
  pr[PR / push to main] --> chg{which services<br/>changed?}
  chg --> test[unit tests] --> build[docker build arm64] --> scan[Trivy scan<br/>HIGH/CRITICAL = fail] --> ci[✔ ci check]
  tag["git tag cart/v1.1.0"] --> parse[check tag format] --> exists{version already<br/>in ECR?}
  exists -->|yes| stop[✘ refuse]
  exists -->|no| b2[build] --> s2[Trivy scan] --> push[push to ECR<br/>+ SBOM + provenance]
```

- **ci.yml** runs on every PR and push. Only the services that changed are tested, built and scanned.
- **release.yml** runs on a **tag**. It builds only the service named in the tag.

### 5.2 Infra repos (`retail-platform-infra`, `retail-infra`)

```mermaid
flowchart LR
  subgraph PR["pr.yml (on pull request)"]
    s[fmt · validate · tflint · Trivy config] --> p[terraform plan<br/>read-only role]
  end
  subgraph Deploy["deploy.yml (on merge to main)"]
    d[apply dev] --> sm[smoke test] --> pp[plan prod<br/>save to S3] --> ap{{approval}} --> pa[apply the saved plan] --> sm2[smoke test]
  end
  subgraph Destroy["destroy.yml (manual)"]
    x[type the name to confirm] --> y[terraform destroy]
  end
  PR -->|merge| Deploy
```

- The PR **plan** is shown on the PR, so the change is reviewed before merge.
- **Smoke test:** `curl` on `/` (DNS, TLS, ALB, ui) and on `/catalog` (ui → catalog → MySQL), with retries.
- **Destroy** must be started by hand and the name typed again, so it can't happen by accident.

### 5.3 Bootstrap

`ci.yml` checks only (fmt, validate, lint, scan). There is **no apply in CI**: the layer that creates the CI roles must not be changed by CI.

---

## 6. How images are tagged

Each service is versioned **on its own** with semantic versioning.

```mermaid
flowchart LR
  t["git tag<br/><b>checkout/v1.1.0</b>"] --> r[release.yml] --> img["ECR image<br/><b>retail-store/checkout:1.1.0</b>"]
```

| Rule | Why |
|---|---|
| Tag format `<service>/vX.Y.Z` | Release one service without touching the others |
| ECR tags are **immutable** | `1.1.0` always means the same bytes; it can't be overwritten |
| The pipeline also refuses if the version exists | Clear error early |
| No `latest` tag | You always know exactly what runs |
| SBOM + provenance attached | Security audit: what's inside, who built it |
| Push tags **one at a time** | GitHub does not start workflows if more than 3 tags are pushed at once |

Current: all 5 services at **1.1.0** (Spring Boot 4, Node 24, CVE fixes). Prod tfvars are still at 1.0.0.

---

## 7. How a deployment is done

The version that runs is written in Git, in `retail-infra/terraform/environments/<env>/terraform.tfvars`:

```hcl
service_versions = {
  ui = "1.1.0", catalog = "1.1.0", cart = "1.1.0", checkout = "1.1.0", orders = "1.1.0"
}
```

```mermaid
flowchart LR
  a[edit service_versions<br/>in a PR] --> b[plan shows: new task definition<br/>for that service only] --> c[merge] --> d[terraform apply] --> e[ECS rolling update]
  e --> f{new task healthy?}
  f -->|yes| g[old task stopped ✔]
  f -->|no| h[circuit breaker<br/>rolls back automatically]
```

- **Rolling update:** ECS starts the new task, waits until the ALB and container health checks pass, then stops the old one. No downtime.
- **Circuit breaker with rollback:** if the new version keeps failing, ECS returns to the last working version by itself.
- **Start order:** services are created in tiers, back-end first (`catalog`, `cart`, `orders`), then `checkout`, then `ui`. That way the UI does not start before what it calls.
- **Health checks:** `/actuator/health` (Java), `/health` (Go and Node).
- **Rollback by hand:** revert the PR, so the old version goes back into tfvars and is applied again.

---

## 8. How a change goes to prod

```mermaid
flowchart LR
  code[code change] --> prA[PR in retail-app<br/>CI tests + scan] --> m1[merge] --> tag[tag svc/vX.Y.Z] --> ecr[(image in ECR)]
  ecr --> prB[PR in retail-infra:<br/>bump the version in dev and prod tfvars] --> m2[merge]
  m2 --> dev[apply dev] --> smoke[smoke test ✔] --> plan[prod plan saved to S3]
  plan --> appr{{reviewer approves<br/>in GitHub 'production'}} --> prod[apply exactly that plan] --> smoke2[prod smoke test ✔]
```

**The prod safety rules:**
1. Prod runs only **after dev passed** in the same run, from the same commit.
2. The prod plan is **saved to S3**, and what's applied is **exactly the plan that was approved**. Nothing can change in between.
3. A human must approve in the GitHub `production` environment.
4. Prod is switched off by the repo variable `PRODUCTION_ENABLED`. It is off now, to save cost.
5. Prod is stronger than dev: Multi-AZ databases, deletion protection, WAF, more tasks.

**Same image, every environment:** the image is built **once**. Dev and prod run the same `1.1.0` bytes; only the configuration differs.

---

## 9. Security (least privilege)

```mermaid
flowchart LR
  gh[GitHub Actions job<br/>in environment X] -->|OIDC token| sts[AWS STS] -->|"only if repo + environment match"| role[role for this repo × env]
  role -. limited by .-> pb[permissions boundary<br/>retail-permissions-boundary]
```

| Who | Can do | Cannot do |
|---|---|---|
| PR plan roles | Read only | Change anything |
| app release role | Push to `retail-store/*` in ECR | Anything else |
| infra deploy role | Manage the workload; pass only `retail-workload-*` roles | Touch the VPC, bootstrap or the Route53 zone itself |
| Roles created by CI | Must carry the permissions boundary | Escalate past the boundary |
| **ui** task | Nothing in AWS (Bedrock chat only if switched on) | — |
| **cart** task | Its DynamoDB table | Other tables |
| **orders** task | Send to its SQS queue | Read other queues |
| **catalog**, **checkout** | No AWS API at all | — |

Also:
- No access keys anywhere.
- DB passwords live in Secrets Manager.
- Everything is encrypted with KMS.
- Containers run in private subnets with no internet route.
- Security groups allow only the paths that are needed: ALB → ui → services → each DB.
- Actions are pinned by SHA.
- Trivy runs on the code, the images and the Terraform.

---

## 10. Cost and teardown

| | Cost |
|---|---|
| Dev running | ~$0.20/hour (Fargate, 2 small RDS, Valkey, ALB, VPC endpoints) |
| No NAT gateway | saves ~$70/month |
| ARM64 Fargate | ~20% cheaper than x86 |
| Everything destroyed | ~$0 (only S3 state, IAM, Route53 zone: cents) |

**Teardown order** is the reverse of build order, using `destroy.yml` in each repo:

```mermaid
flowchart LR
  a[retail-infra dev] --> b[platform dev] --> c[platform shared<br/>ECR] --> d[audit with AWS CLI:<br/>nothing billable left]
```

Bootstrap and the Route53 zone **stay**: they cost nothing, and the zone is protected with `prevent_destroy`.

---

## 11. Likely questions, short answers

| Question | Answer |
|---|---|
| Why ECS Fargate and not EKS? | 5 services don't need Kubernetes. Fargate: no cluster to run, no nodes to patch, pay per task, and ECS has Service Connect and the circuit breaker built in |
| Why no NAT gateway? | VPC endpoints give private access to the AWS services the tasks need. Cheaper, and tasks can't reach the internet |
| How do services find each other? | ECS Service Connect (Cloud Map): `http://catalog:8080` |
| How are secrets handled? | RDS creates the password in Secrets Manager; ECS injects it at start. Never in Git or images |
| How does Terraform state work? | S3 bucket, one key per repo and environment, S3 native lock file (no DynamoDB lock table needed) |
| How do layers share values? | Through SSM Parameter Store `/retail-store/...`, never by reading another layer's state |
| How do you release one service? | Tag `cart/v1.2.0` → image in ECR → PR that changes only `cart` in tfvars |
| How do you roll back? | Automatic: circuit breaker. By hand: revert the tfvars PR |
| How is prod protected? | Dev first, saved plan, human approval, applies exactly what was approved, WAF, Multi-AZ, deletion protection |
| How does GitHub log in to AWS? | OIDC: a short-lived token per job, trusted only for that repo and environment |
| What stops CI from doing too much? | Separate role per repo × env, read-only plan roles, permissions boundary |
| What if an order event can't be processed? | It goes to the DLQ, and an alarm sends an email |
| How do you know it's healthy? | Health checks, the smoke test after each deploy, CloudWatch alarms → email |
| How do you know an image is safe? | Trivy fails the build on HIGH/CRITICAL; SBOM lists the contents; tags are immutable |
| How are dependencies kept up to date? | Dependabot PRs. Release 1.1.0 moved to Spring Boot 4, Node 24 and NestJS 12, and fixed 3 Go CVEs |
| Was it tested for real? | Yes. Full deploy on dev, order placed in the browser, the same order ID found in SQS, then everything destroyed: [proof](proof/dev-1.1.0/README.md) |
| What would you add next? | A container start-up check in CI, retries in the ui, tracing (OpenTelemetry → X-Ray) + a CloudWatch dashboard, and one prod-path dry run |
