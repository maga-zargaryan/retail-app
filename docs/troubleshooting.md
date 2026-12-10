# Troubleshooting

Problems met while building and testing this project, with their cause and fix.

| Symptom | Cause | Fix |
|---|---|---|
| `ui` returns 500 on `/catalog`; ui logs `UnknownHostException: catalog` | Service Connect only gives a task the names of services that exist **when the task starts**. All services were created in parallel, so `ui`/`checkout` started first. | retail-infra creates services in call order (catalog, cart, orders → checkout → ui). On a running environment: `aws ecs update-service --force-new-deployment` for checkout, then ui. |
| `CreateCluster`: *ECS Service Linked Role is not ready* | First ECS cluster in the account: the service-linked role is created on first use and was not ready yet. | Re-run the deploy. The role is permanent, so it happens once per account. |
| Platform apply: `ServiceLinkedRoleNotFoundFault` (ElastiCache subnet group) | ElastiCache's service-linked role did not exist and the platform role could not create it. | Bootstrap allows `iam:CreateServiceLinkedRole` for `elasticache.amazonaws.com` (condition on the service name). |
| Pushed several release tags, no workflow started | GitHub does not create events for pushes with more than three tags. | Push tags one at a time. |
| Release fails: image tag already exists | ECR tags are immutable; that version was already released. | Release a new version. After a destroy the repositories are new and the old tags can be re-run. |
| PR plan fails: `reading SSM Parameter (/retail-store/dev/…): couldn't find resource` | The platform layer for that environment is not deployed (or is being destroyed). | Deploy retail-platform-infra first, then re-run the failed plan job. |
| Trivy fails the image build on a dependency CVE | A fixable HIGH/CRITICAL vulnerability in a library or base package. | Upgrade the dependency. If the fix needs a major upgrade, add it to `.trivyignore` with a reason and an `exp:` date. |
| ECR lifecycle rule for untagged images would break releases | Releases are OCI indexes; the image and its SBOM/provenance manifests are stored untagged, so an "expire untagged" rule would delete parts of every release. | The lifecycle policy counts only tagged releases; there is no untagged rule. |
| `gh pr create` targeted the upstream AWS repository | The clone still had the upstream as default. | `gh repo set-default maga-zargaryan/retail-app`, or pass `--repo`. |
