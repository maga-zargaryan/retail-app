# Operations

Environments are **built for a test and destroyed straight after**. Only
retail-bootstrap and the Route53 zone stay; they cost close to nothing.

## Bring an environment up (dev)

```text
1. retail-platform-infra  Actions → Deploy → Run workflow     shared + dev   ~10 min
2. retail-app             release the images (once ECR exists)               ~5 min
3. retail-infra           Actions → Deploy → Run workflow     dev + smoke    ~15–20 min
```

Step 2, the first time: `git tag <service>/v1.0.0 && git push origin <service>/v1.0.0`
for each service. After a destroy the tags still exist but the images were deleted with
the repositories; re-run the release workflow of each tag (Actions → Release → the tag's
run → Re-run all jobs).

Push release tags **one at a time**: GitHub does not start workflows for a push that
contains more than three tags.

## Test

The deploy's smoke test already checks `/` (DNS, TLS, ALB, ui) and `/catalog`
(ui → catalog → MySQL). A full manual test:

| Step | Proves |
|---|---|
| Open `https://dev.shop.margarita.c-loud.am/catalog` | ALB, ui, catalog, MySQL |
| Add a product to the cart | cart, DynamoDB |
| Go through checkout (any test data) | checkout, Valkey |
| Purchase → "Order ID" shown | orders, PostgreSQL |
| Read the order event from SQS (below) | orders → SQS |

```bash
q=$(aws sqs get-queue-url --queue-name retail-dev-orders-events --query QueueUrl --output text)
aws sqs receive-message --queue-url "$q" --visibility-timeout 0 --wait-time-seconds 15
```

### Looking inside

```bash
# Service status
aws ecs describe-services --cluster retail-dev --services ui catalog cart checkout orders \
  --query 'services[].[serviceName,runningCount,desiredCount,deployments[0].rolloutState]' --output table

# Logs of one service (last 15 minutes)
aws logs tail /retail-store/dev/catalog --since 15m --follow

# Shell inside a running task (ECS Exec; no SSH, no bastion)
aws ecs execute-command --cluster retail-dev --task <task-id> --container catalog \
  --interactive --command "/bin/sh"
```

## Tear down

Always in reverse order, each from GitHub Actions → Destroy (type the name to confirm):

```text
1. retail-infra           destroy.yml  environment = dev
2. retail-platform-infra  destroy.yml  stack = dev
3. retail-platform-infra  destroy.yml  stack = shared     (deletes ECR repositories and images)
```

Everything is designed to delete in one go: RDS without final snapshots in this
project, ECR repositories and log buckets with `force_delete`/`force_destroy`, log
groups managed by Terraform, KMS keys scheduled for deletion (not billed while pending).

### Check nothing is left

```bash
export AWS_REGION=eu-west-1
aws ec2 describe-vpcs --query 'Vpcs[?IsDefault==`false`].VpcId' --output text
aws ec2 describe-vpc-endpoints --query 'VpcEndpoints[].VpcEndpointId' --output text
aws ecs list-clusters --output text
aws rds describe-db-instances --query 'DBInstances[].DBInstanceIdentifier' --output text
aws elasticache describe-replication-groups --query 'ReplicationGroups[].ReplicationGroupId' --output text
aws elbv2 describe-load-balancers --query 'LoadBalancers[].LoadBalancerName' --output text
aws ecr describe-repositories --query 'repositories[].repositoryName' --output text
```

All of them should print nothing.

## Production

1. Set `production_enabled = true` in retail-bootstrap's `config/bootstrap.tfvars` and apply
   (sets `PRODUCTION_ENABLED` in the repositories).
2. Run the deploy workflows as for dev; each stops at the `production` environment
   for approval after showing the plan in the job summary.
3. Destroy prod (`destroy.yml` with `prod`) in the same order, then set the flag back to `false`.

## Cost

| | Running | Stopped (destroyed) |
|---|---|---|
| bootstrap + zone | ~ $0.50 / month (hosted zone) | same |
| dev environment | roughly $0.40–0.50 per hour (endpoints, ALB, 2 × RDS, cache, Fargate tasks) | $0 |
| prod environment | roughly 2–3 × dev (two AZs, Multi-AZ RDS, replica, WAF) | $0 |

The largest fixed costs are the interface VPC endpoints and the databases, which is why
environments are destroyed after each test. The `retail-store-monthly` budget emails
an alert at 50 % actual and 100 % forecast spend.
