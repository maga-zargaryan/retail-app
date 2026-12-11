# Proof: running on AWS (dev)

> **Latest:** [release 1.1.0 user experience walkthrough](dev-1.1.0/README.md), 7 screenshots with the domain visible, 2026-12-11.

Captured on **2026-12-10** from a fresh dev deployment (deploy → test → destroy).

## The shop, live at `https://dev.shop.margarita.c-loud.am`

| Catalog (ui → catalog → RDS MySQL) | Order placed (checkout → orders → Postgres → SQS) |
|---|---|
| ![catalog](1-catalog.jpg) | ![order](2-order-placed.jpg) |

## End to end, one order traced through every service

```mermaid
flowchart LR
  b([Browser]) -->|HTTPS 200| alb[ALB] --> ui
  ui -->|products| catalog --> mysql[(MySQL)]
  ui -->|add item| cart --> ddb[(DynamoDB)]
  ui -->|checkout steps| checkout --> valkey[(Valkey)]
  checkout -->|purchase| orders --> pg[(Postgres)]
  orders -->|"event: order ccb1072f…"| sqs[[SQS]]
```

| Check | Result |
|---|---|
| All 5 ECS services | `runningCount = desiredCount`, rollout `COMPLETED` |
| Service start order (fix for Service Connect) | catalog/cart/orders 16:05 → checkout 16:08 → ui 16:10, no manual restart |
| Public URL `/` and `/catalog` | HTTP 200 (smoke test) |
| Images | `retail-store/<service>:1.0.0` (immutable release tags) |
| Order in the browser | Order ID `ccb1072f-b72a-4922-bfe5-f699b3697261` |
| Same order on SQS | Message body contains the same order ID |
| RDS MySQL 8.4 / PostgreSQL 17 | `available`, storage encrypted |
| ElastiCache Valkey | `available`, TLS in transit + at rest |
| DynamoDB carts | `ACTIVE`, KMS-encrypted, index `idx_global_customerId` |

Raw command output: [aws-evidence.txt](aws-evidence.txt)

## Torn down afterwards

The environment was destroyed straight after the test (retail-infra dev → platform dev →
platform shared) and an audit of the account showed no VPCs, endpoints, ECS, RDS,
ElastiCache, load balancers, ECR repositories, DynamoDB tables or queues left.
