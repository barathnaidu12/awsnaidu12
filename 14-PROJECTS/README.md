# Portfolio Projects

Build projects incrementally. Each project should include architecture, prerequisites, cost notes, deployment instructions, security decisions, screenshots or sanitized evidence, monitoring, failure tests and cleanup steps.

## Project 1: Secure static website
S3 + CloudFront + ACM + Route 53. Keep the bucket private and use an origin access control. Demonstrate HTTPS, cache behaviour and invalidation.

## Project 2: Highly available web application
VPC across two AZs, public load balancer, private EC2 Auto Scaling group, security groups, CloudWatch alarms and Systems Manager access. Demonstrate instance replacement and health checks.

## Project 3: Serverless REST API
API Gateway + Lambda + DynamoDB. Add validation, authentication, structured logs, throttling, retries and idempotency.

## Project 4: Container delivery pipeline
Docker → ECR → ECS or EKS, CI pipeline, image scanning, deployment health checks and rollback.

## Project 5: Terraform environment
Build a reusable VPC and application stack with variables, outputs, remote state, plan review and safe teardown.

## Project 6: Monitoring and incident response
CloudWatch dashboards/alarms, CloudTrail investigation, SNS notification and a documented incident runbook.

## Acceptance checklist
- Architecture diagram and threat considerations.
- Repeatable setup using documented commands or IaC.
- No secrets committed; least-privilege permissions.
- Logs, metrics and alerts tested.
- Failure scenario demonstrated.
- Cost estimate and resource cleanup verified.


## Detailed build guides

The following seven project specifications are now available. They are implementation guides, not claims that resources have been deployed or tested in an AWS account.

1. [Highly available three-tier application](01-three-tier-ha/README.md) — ALB, multi-AZ private compute, RDS, monitoring and recovery.
2. [Serverless order processing](02-serverless-orders/README.md) — API Gateway, Lambda, DynamoDB, SQS, DLQ and idempotency.
3. [ECS containerized microservices](03-ecs-microservices/README.md) — ECR, ECS Fargate, ALB, autoscaling and rollback.
4. [EKS platform](04-eks-platform/README.md) — workload identity, GitOps, observability and controlled upgrades.
5. [Multi-account landing zone](05-multi-account-landing-zone/README.md) — Organizations, centralized audit, delegated security and guardrails.
6. [Backup and DR exercise](06-backup-dr-exercise/README.md) — AWS Backup, isolated restore, measured RPO/RTO.
7. [FinOps before/after report](07-finops-before-after/README.md) — billing baseline, optimization experiments and measured outcomes.

For each project, create a separate evidence folder or sanitized report containing tool versions, architecture, plan/apply logs, validation output, failure tests, cost notes and teardown confirmation. Never commit credentials, kubeconfigs, private keys, customer data or unredacted account details.
