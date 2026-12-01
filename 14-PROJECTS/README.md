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
