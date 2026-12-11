# Retail Store documentation

Documentation for the whole project. Each infrastructure repository also has its
own `docs/` for the details of its layer.

| Document | Read it for |
|---|---|
| [**Complete guide**](GUIDE.md) | **Start here: how it all works, with diagrams and answers to likely questions** |
| [**Cheat sheet**](cheatsheet.md) | **Everything on one page: graphs, steps done, likely questions** |
| [**Proof**](proof/README.md) | **Screenshots and AWS output from the live dev test** · [user experience 1.1.0](proof/dev-1.1.0/README.md) |
| [Architecture](architecture.md) | What runs where, every AWS service used and why, how a request flows |
| [Delivery](delivery.md) | CI, image releases, infrastructure pipelines, promotion dev → prod |
| [Security](security.md) | Identities and permissions, network isolation, encryption, supply chain |
| [Operations](operations.md) | Bringing an environment up, testing it, tearing it down, costs |
| [Troubleshooting](troubleshooting.md) | Problems met while building this and how they were solved |
| [Decisions](decisions.md) | The main design choices and their trade-offs |

## Repositories

All four, grouped by the `retail-store` topic:
[github.com/maga-zargaryan?tab=repositories&q=topic:retail-store](https://github.com/maga-zargaryan?tab=repositories&q=topic%3Aretail-store)

| Repository | Layer | Applied by | Docs |
|---|---|---|---|
| [retail-app](https://github.com/maga-zargaryan/retail-app) | Source of the 5 microservices, image releases | CI (tags) | this folder |
| [retail-bootstrap](https://github.com/maga-zargaryan/retail-bootstrap) | Account foundation: state, CI roles, DNS zone, GitHub settings | administrator, locally | [docs](https://github.com/maga-zargaryan/retail-bootstrap/tree/main/docs) |
| [retail-platform-infra](https://github.com/maga-zargaryan/retail-platform-infra) | Network, keys, certificates, image repositories | CI | [docs](https://github.com/maga-zargaryan/retail-platform-infra/tree/main/docs) |
| [retail-infra](https://github.com/maga-zargaryan/retail-infra) | ECS Fargate workload, data stores, edge, alarms | CI | [docs](https://github.com/maga-zargaryan/retail-infra/tree/main/docs) |

```text
retail-bootstrap ──► retail-platform-infra ──► retail-infra
   (roles, state)       (VPC, KMS, ACM, ECR)      (ECS, RDS, ALB …)
                               ▲                        ▲
retail-app ── image release ───┘ (ECR)                  │
           └── version bump PR ─────────────────────────┘
```
