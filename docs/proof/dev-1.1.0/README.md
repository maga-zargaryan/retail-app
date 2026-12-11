# User experience: release 1.1.0 on dev

Captured on **2026-12-11** in Chrome against the live dev environment, with the address bar visible in every screenshot. Release 1.1.0 is Spring Boot 4 (ui, cart, orders), Node.js 24 and NestJS 12 (checkout), and updated dependencies with vulnerability fixes (catalog). The environment was destroyed after the test.

```mermaid
flowchart LR
  h[1 Home] --> c[2 Catalog] --> k[3 Cart] --> a[4 Address] --> d[5 Delivery] --> p[6 Payment] --> o[7 Order placed]
```

| Step | What happens behind it | Screenshot |
|---|---|---|
| 1. Home | Route53 → ALB (TLS 1.3, Amazon certificate) → **ui** | ![home](1-home.webp) |
| 2. Catalog | ui → **catalog** → RDS MySQL | ![catalog](2-catalog.webp) |
| 3. Cart | ui → **cart** → DynamoDB | ![cart](3-cart.webp) |
| 4. Address | ui → **checkout** → Valkey (session) | ![address](4-address.webp) |
| 5. Delivery | **checkout** adds taxes ($5) | ![delivery](5-delivery.webp) |
| 6. Payment | **checkout** adds shipping ($10); test card only | ![payment](6-payment.webp) |
| 7. Order placed | checkout → **orders** → Postgres → SQS event | ![order placed](7-order-placed.webp) |

## The same order seen in AWS

Order **`4a164a18-a146-40a4-b55f-36f23be9aa4a`** from screenshot 7 arrived on the `retail-dev-orders-events` queue:

```json
{"order":{"id":"4a164a18-a146-40a4-b55f-36f23be9aa4a","orderItems":[{"productId":"a1258cd2-176c-4507-ade6-746dab5ad625","quantity":1,"unitCost":0,"totalCost":10000}]}}
```

Orders saves to Postgres before it publishes, so the event also proves the save.

| Check | Result |
|---|---|
| ECS services | all 5 at `1/1`, rollout `COMPLETED` |
| Images | `ui`, `catalog`, `cart`, `checkout`, `orders` all `1.1.0` |
| HTTPS | TLS 1.3, `CN=dev.shop.margarita.c-loud.am`, issuer Amazon |
| Pages | `/`, `/catalog`, `/cart` return `200` |
| Data stores | RDS MySQL 8.4 and Postgres 17 encrypted; Valkey TLS and at-rest encryption; DynamoDB KMS |

Full command output: [aws-evidence.txt](aws-evidence.txt). Earlier 1.0.0 run: [../README.md](../README.md).
