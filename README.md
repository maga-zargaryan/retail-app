# retail-app

> **Retail Store** · **retail-app** (source) · [retail-bootstrap](https://github.com/maga-zargaryan/retail-bootstrap) → [retail-platform-infra](https://github.com/maga-zargaryan/retail-platform-infra) → [retail-infra](https://github.com/maga-zargaryan/retail-infra)

A retail store built as five microservices, deployed to AWS with ECS Fargate.
This repository holds the service source and the pipelines that turn each service
into a released container image. The infrastructure lives in three Terraform
repositories, one per layer.

Based on the [AWS Containers Retail Sample](https://github.com/aws-containers/retail-store-sample-app)
(MIT-0); see [LICENSE](LICENSE) and each service's `ATTRIBUTION.md`.

> 📘 **New here? Read the [complete guide](docs/GUIDE.md)**: the app, AWS services, pipelines, image tags, deployment, prod promotion and tools, with diagrams.

## How the projects link

Four repositories, applied in this order. Each one hands its outputs to the next through **SSM Parameter Store** (`/retail-store/...`), never through another repo's Terraform state. Images travel through **ECR**; the version that runs is chosen in retail-infra.

```mermaid
flowchart LR
  B["retail-bootstrap<br/>state bucket · CI roles · GitHub settings · DNS zone"]
  P["retail-platform-infra<br/>ECR · VPC · endpoints · KMS · certificate"]
  A["retail-app<br/>5 services · tests · scans · images"]
  I["retail-infra<br/>ECS · databases · queue · ALB · alarms"]
  B -- "SSM: zone, boundary<br/>OIDC roles" --> P
  B -- "OIDC release role" --> A
  P -- "SSM: VPC, subnets, KMS, cert" --> I
  P -- "ECR repositories" --> A
  A -- "image svc:X.Y.Z<br/>(tag svc/vX.Y.Z)" --> I
  style A stroke-width:4px
```

| Repository | Gives | Takes |
|---|---|---|
| [retail-bootstrap](https://github.com/maga-zargaryan/retail-bootstrap) | state bucket, CI roles (OIDC), GitHub environments, `/retail-store/route53_*` | nothing (applied by an admin, locally) |
| [retail-platform-infra](https://github.com/maga-zargaryan/retail-platform-infra) | ECR repos, `/retail-store/<env>/*` (VPC, subnets, KMS, certificate) | bootstrap roles and zone |
| [retail-app](https://github.com/maga-zargaryan/retail-app) | images `retail-store/<svc>:X.Y.Z` in ECR | ECR repos, release role |
| [retail-infra](https://github.com/maga-zargaryan/retail-infra) | the running shop at `dev.shop.margarita.c-loud.am` | everything above, and `service_versions` picks the images |

Full guide with every diagram: [retail-app/docs](https://github.com/maga-zargaryan/retail-app/tree/main/docs) · one-page [cheat sheet](https://github.com/maga-zargaryan/retail-app/blob/main/docs/cheatsheet.md).

## Documentation

Full project documentation is in [docs/](docs/README.md): architecture, delivery,
security, operations, troubleshooting and design decisions.

## Services

| Service | Language | Data store on AWS | Role |
|---|---|---|---|
| [ui](src/ui) | Java 21 (Spring Boot) | none | Storefront; the only public entry point |
| [catalog](src/catalog) | Go | RDS MySQL | Product catalog API |
| [cart](src/cart) | Java 21 (Spring Boot) | DynamoDB | Shopping carts API |
| [checkout](src/checkout) | Node.js 20 (NestJS) | ElastiCache (Valkey) | Orchestrates checkout, hands the order to orders |
| [orders](src/orders) | Java 21 (Spring Boot) | RDS PostgreSQL + SQS events | Orders API, publishes order events |

`src/recommendations` is an API contract only; the UI ships a built-in stand-in.
`src/e2e` (Cypress) and `src/load-generator` (Artillery) exercise a running store.

```text
                Browser
                   │ HTTPS
                ┌──▼──┐
                │ ui  │
                └┬─┬─┬┘
       ┌─────────┘ │ └───────────┐
       ▼           ▼             ▼
   catalog       cart        checkout ──► orders ──► SQS
      │            │             │           │
   RDS MySQL    DynamoDB    ElastiCache  RDS PostgreSQL
```

Every service runs with in-memory stores by default, so the whole store also runs
locally without AWS (see [Local development](#local-development)).

## Platform

| Layer | Repository | What it owns |
|---|---|---|
| Bootstrap | retail-bootstrap | State bucket, CI roles (GitHub OIDC), permissions boundary, Route53 zone (imported), GitHub settings |
| Platform | retail-platform-infra | ECR repositories, dev/prod VPCs (no NAT, VPC endpoints), KMS keys, ACM certificates |
| Workload | retail-infra | ECS Fargate services + Service Connect, RDS, ElastiCache, DynamoDB, SQS, ALB, DNS, alarms |

Layers exchange values only through SSM Parameter Store (`/retail-store/...`).
Environments are built for a test and destroyed straight after; only bootstrap stays.

## Delivery

```text
pull request ─► ci.yml: per changed service → unit tests → ARM64 image build → Trivy scan → "ci"
merge        ─► same checks on main
tag <service>/vX.Y.Z ─► release.yml → build → scan → push retail-store/<service>:X.Y.Z (+SBOM, provenance)
                       → PR in retail-infra bumps service_versions.<service> (dev first, then prod)
```

| Workflow | Trigger | What it does |
|---|---|---|
| `ci.yml` | pull request, push to `main` | Only services whose folder changed: tests, `docker build` (linux/arm64, native ARM runner), Trivy image scan (HIGH/CRITICAL, fixable). Single required check `ci`. |
| `release.yml` | tag `<service>/vX.Y.Z` | `release` environment (tags only), OIDC role that can only push to `retail-store/*`; refuses an existing version; scans before pushing; SBOM + provenance attached. |

Each microservice is versioned and released on its own; ECR tags are immutable.

### Releasing a service

```bash
git tag catalog/v1.0.0 && git push origin catalog/v1.0.0
```

## Local development

```bash
cd src/app
DB_PASSWORD=localpass docker compose up --build
```

Open http://localhost:8888. Each service's README lists its settings
(`RETAIL_<SERVICE>_*` environment variables).

## Security

- No long-lived AWS keys anywhere: CI uses GitHub OIDC, workloads use ECS task roles.
- Images: non-root user, minimal Amazon Linux 2023 base, patched at build time,
  scanned in CI, at release and again by ECR on push.
- Dependencies and base images are kept current by Dependabot.
