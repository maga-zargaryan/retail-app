# Architecture

## The application

Five microservices, each with its own data store. Only `ui` is reachable from the
internet; the others are reached by name inside the cluster.

| Service | Language | Talks to | Data store on AWS | Port |
|---|---|---|---|---|
| ui | Java 21, Spring Boot | catalog, cart, checkout, orders | none | 8080 |
| catalog | Go (Gin) | – | RDS MySQL 8.4 | 8080 |
| cart | Java 21, Spring Boot | – | DynamoDB | 8080 |
| checkout | Node.js 20, NestJS | orders | ElastiCache (Valkey 8, TLS) | 8080 |
| orders | Java 21, Spring Boot | – | RDS PostgreSQL 17, SQS (events) | 8080 |

## Runtime on AWS (one environment)

```text
 Browser ── HTTPS ──► Route53  dev.shop.margarita.c-loud.am  (A alias)
                         │
            ┌────────────▼────────────┐ public subnets (2 AZ)
            │ ALB  TLS 1.3/1.2 (ACM)   │ HTTP → HTTPS redirect, access logs → S3
            │ WAF (prod only)          │
            └────────────┬────────────┘
 ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┼ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─  app subnets: no internet route
                      ┌──▼──┐
                      │ ui  │──── Service Connect (http://<service>:8080) ────┐
                      └─────┘            │               │                 │
                 ┌─────────┐       ┌─────▼──┐      ┌─────▼────┐       ┌────▼───┐
                 │ catalog │       │  cart  │      │ checkout │──────►│ orders │
                 └────┬────┘       └────┬───┘      └────┬─────┘       └─┬────┬─┘
 ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─┼─ ─ ─ ─ ─ ─ ─ ─ ┼ ─ ─ ─ ─ ─ ─ ─ ┼ ─ ─ ─ ─ ─ ─ ─ ┼ ─ ─ ┼ ─  db subnets / AWS APIs
                 RDS MySQL         DynamoDB        ElastiCache      RDS       SQS
                                (gateway endpoint)  Valkey (TLS)   Postgres  (+ DLQ)

 Tasks reach AWS APIs only through VPC endpoints: ECR, logs, Secrets Manager, SSM,
 ECS, SQS (interface) and S3, DynamoDB (gateway). There is no NAT gateway.
```

### A purchase, step by step

1. The browser opens `https://dev.shop…`; Route53 resolves to the ALB, which terminates TLS.
2. The ALB forwards to a healthy `ui` task (target group health check `/actuator/health`).
3. `ui` calls `catalog` for products → `catalog` reads MySQL.
4. "Add to cart" → `ui` calls `cart` → item written to the DynamoDB table.
5. Checkout steps → `ui` calls `checkout` → state kept in Valkey.
6. "Purchase" → `checkout` calls `orders` → order stored in PostgreSQL and an
   order event published to SQS (visible after a 10 s delay).

## AWS services used

| Service | Used for | Why this one |
|---|---|---|
| **ECS on Fargate (ARM64/Graviton)** | Runs the 5 services | No servers or cluster nodes to manage; Graviton is cheaper per vCPU |
| **ECS Service Connect + Cloud Map** | Service-to-service calls by name | Built-in discovery, retries and per-call metrics; no internal load balancers |
| **Application Load Balancer** | Public HTTPS entry, health checks | Native ECS integration, TLS termination with ACM |
| **AWS WAF** (prod) | Managed rule sets, IP reputation, rate limit | Blocks common attacks before they reach `ui` |
| **Route53** | DNS for the shop (alias to the ALB) | Existing zone, imported and protected |
| **ACM** | TLS certificate, DNS-validated | Free, renewed automatically |
| **RDS MySQL / PostgreSQL** | catalog / orders databases | Managed backups, patching, Multi-AZ in prod; managed master password |
| **ElastiCache (Valkey)** | checkout session state | Managed Redis-compatible cache with TLS and encryption at rest |
| **DynamoDB** | carts | Serverless key-value store, pay per request |
| **SQS (+ DLQ)** | order events | Decouples orders from future consumers; failed messages kept in the DLQ |
| **Secrets Manager** | Database credentials | Created and rotated by RDS; injected into tasks by ECS |
| **KMS** | Encryption keys (one per environment, one for images) | Customer-managed keys, usable only through named AWS services |
| **ECR** | Container images | Private, immutable tags, scan on push, KMS-encrypted |
| **VPC + endpoints** | Private network | Tasks have no internet access at all |
| **CloudWatch Logs / Alarms, SNS** | Logs, alarms, email alerts | Encrypted log groups per service; alarms for 5xx, latency, CPU, memory, storage, DLQ |
| **S3** | Terraform state, reviewed prod plans, ALB access logs | Versioned, encrypted, TLS-only |
| **SSM Parameter Store** | Hand-over of values between layers | Layers never read each other's Terraform state |
| **IAM + GitHub OIDC** | CI and workload identities | No long-lived keys anywhere |
| **AWS Budgets** | Monthly cost alerts | Warns at 50 % actual and 100 % forecast |

## Environments

| | dev | prod |
|---|---|---|
| Domain | `dev.shop.margarita.c-loud.am` | `shop.margarita.c-loud.am` |
| VPC | `10.40.0.0/16` | `10.50.0.0/16` |
| Tasks per service | 1 (autoscale to 2) | 2 (autoscale to 4), across 2 AZs |
| RDS | db.t4g.micro, single AZ | db.t4g.small, Multi-AZ |
| Cache | 1 node | primary + replica, automatic failover |
| Interface endpoints | 1 AZ | 2 AZ |
| WAF | off | on |
| Deploy | automatic from `main` | saved plan + manual approval, only when `PRODUCTION_ENABLED=true` |

Both environments are built for a test and destroyed afterwards (see [Operations](operations.md)).

## How the layers hand over values

Layers never read another layer's Terraform state. Each one publishes what the
next one needs to SSM Parameter Store:

```text
retail-bootstrap      → /retail-store/{route53_zone_id, route53_zone_name, boundary_arn}
retail-platform-infra → /retail-store/shared/{ecr_registry, ecr/<service>, kms_key_arn}
                        /retail-store/<env>/{vpc_id, subnet ids, kms_key_arn, acm_certificate_arn, …}
retail-infra          → reads the above
```

This keeps each repository deployable and destroyable on its own, with an explicit,
documented contract between them.
