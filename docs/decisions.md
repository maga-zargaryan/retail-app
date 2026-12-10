# Decisions

Short records of the main design choices: what was chosen, what else was
considered, and why.

### 1. ECS Fargate rather than EKS or EC2

Five small services do not need Kubernetes. Fargate removes node management and
patching, integrates natively with ALB, IAM task roles, Secrets Manager and Service
Connect, and costs nothing when the service count is zero. EKS would add a control
plane fee and cluster operations with no benefit at this size.

### 2. Four repositories, one per layer

`retail-app` (source + images), `retail-bootstrap` (account foundation),
`retail-platform-infra` (network, keys, registries) and `retail-infra` (workload).
Layers change at different speeds and need different permissions; separate repositories
give each its own pipeline, state and least-privilege role. The five services stay in one
repository because they are released independently by tag anyway.

### 3. SSM Parameter Store as the contract between layers

No `terraform_remote_state`. Each layer publishes named parameters and the next reads
them. Layers do not need read access to each other's state, the interface is explicit
and documented, and any layer can be replaced as long as it publishes the same names.

### 4. No NAT gateway

Tasks only need AWS APIs, which VPC endpoints provide privately. This removes
internet egress entirely (a security gain) and the NAT gateway's hourly and data
cost. Trade-off: every AWS API a service needs must have an endpoint.

### 5. Service Connect instead of internal load balancers

Services call `http://<name>:8080`. Service Connect adds discovery, retries and
per-call metrics through an Envoy sidecar managed by ECS, without one ALB per service.
Trade-off: services must be created in call order (see [Troubleshooting](troubleshooting.md)).

### 6. Managed secrets, not Terraform-generated passwords

`manage_master_user_password` makes RDS generate and store the password in Secrets
Manager. It never appears in Terraform state, plans or code.

### 7. Immutable, per-service versions

Each service has its own `<service>/vX.Y.Z` tag and an immutable ECR tag, pinned per
environment in `service_versions`. Deployments are reproducible, rollbacks are a one-line
change, and one service can be released without touching the others.

### 8. Saved and approved production plans

Production applies exactly the plan a reviewer approved. The plan is stored in a
private bucket because the repositories are public and plans contain state values.

### 9. Create, test, destroy

Environments are not kept running. Everything is designed to be destroyed in one
pipeline run (no deletion protection or final snapshots in this project, `force_delete`
on repositories and buckets). Only bootstrap and the DNS zone are long-lived. A real
long-lived production would set `protect_data = true`.

### 10. ARM64 everywhere

Images are built on native ARM runners and run on Graviton Fargate: cheaper per vCPU
and faster builds than emulating ARM on x86.
