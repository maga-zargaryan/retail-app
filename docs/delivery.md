# Delivery

Everything reaches AWS through GitHub Actions. No person or pipeline uses
long-lived AWS keys: every job assumes its own IAM role through GitHub OIDC.

## End to end

```text
 developer
   │ pull request (retail-app)
   ▼
 ci.yml ── changed services only ──► unit tests → ARM64 image build → Trivy scan ──► check "ci"
   │ merge to main (branch protection: "ci" must pass)
   ▼
 git tag cart/v1.1.0
   ▼
 release.yml ──► build → Trivy → push retail-store/cart:1.1.0 to ECR (+ SBOM, provenance)
   │
   ▼  pull request in retail-infra: service_versions.cart = "1.1.0" (dev)
 pr.yml ──► fmt · validate · tflint · Trivy config · terraform plan (read-only role) ──► "ci"
   │ merge
   ▼
 deploy.yml ──► apply dev (waits until services are healthy) → smoke test
            ──► prod plan saved to S3 ──► manual approval ──► apply that exact plan → smoke test
```

## Pipelines per repository

| Repository | Workflow | Trigger | What it does |
|---|---|---|---|
| retail-app | `ci.yml` | pull request, push to `main` | For each changed service: tests (Maven / Go / Yarn), `docker build` for linux/arm64 on a native ARM runner, Trivy image scan (fixable HIGH/CRITICAL fail). Aggregated into one check, `ci`. |
| retail-app | `release.yml` | tag `<service>/vX.Y.Z` | `release` environment, role that can only push to `retail-store/*`. Refuses a version that already exists, scans before pushing, attaches SBOM and provenance. |
| retail-platform-infra | `pr.yml` | pull request | Static checks, then a plan per stack (shared, dev, prod) with read-only roles. |
| retail-platform-infra | `deploy.yml` | push to `main` (Terraform changes), manual | shared → dev → prod (plan, approval, apply). |
| retail-platform-infra | `destroy.yml` | manual, type the stack name | Destroys one stack. |
| retail-infra | `pr.yml` | pull request | Static checks, plan for dev and prod. |
| retail-infra | `deploy.yml` | push to `main` (Terraform changes), manual | dev apply + smoke test → prod plan → approval → apply + smoke test. |
| retail-infra | `destroy.yml` | manual, type the environment | Destroys one environment's workload. |
| retail-bootstrap | `ci.yml` | pull request | Static checks only; applied locally by an administrator. |

Common rules in every workflow:

- Third-party actions pinned to a commit SHA (Dependabot keeps them current).
- Minimal `permissions:`; `id-token: write` only where a job assumes an AWS role.
- `concurrency` so two applies never run on the same state; timeouts on every job.
- A force push to `main` never deploys.
- One required status check, `ci`, per repository, so branch protection stays simple.

## Versioning and promotion

- Each microservice is versioned on its own: `catalog/v1.2.0` does not touch the other four.
- ECR tags are **immutable**: a released version can never be overwritten.
- `retail-infra` pins each service in `terraform/environments/<env>/terraform.tfvars`:

  ```hcl
  service_versions = {
    ui       = "1.0.0"
    catalog  = "1.0.0"
    cart     = "1.1.0"   # ← one-line change redeploys only cart
    checkout = "1.0.0"
    orders   = "1.0.0"
  }
  ```

- Promotion is a pull request: change dev, merge, check; then the same line in prod.
- Rollback is the same: set the previous version and merge. If a new version never
  becomes healthy, the ECS deployment circuit breaker rolls it back by itself.

## Production gate

Production stages run only when the repository variable `PRODUCTION_ENABLED` is
`true` (managed by retail-bootstrap). Then:

1. `plan (prod)` writes the plan to the private plan-store bucket (not to workflow
   artifacts, because the repositories are public and plans contain state values).
2. The `production` environment waits for a required reviewer.
3. `apply (prod)` downloads and applies **that exact plan**, then deletes it.

## Dependency updates

Dependabot opens weekly pull requests for GitHub Actions, Terraform providers and
modules, Maven, Go modules, npm and Docker base images. They go through the same
`ci` check as any other change.
