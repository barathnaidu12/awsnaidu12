# Project 1 — Highly Available Three-Tier AWS Application

## Outcome
Deploy a web/API/data application across at least two Availability Zones using repeatable infrastructure, private compute/data tiers, health checks, monitoring and a tested recovery procedure. This guide is a build specification; deployment evidence must be added after a real sandbox run.

## Architecture
Internet → Application Load Balancer (public subnets, two AZs) → EC2 Auto Scaling application tier (private subnets) → RDS Multi-AZ database (isolated subnets). Use Systems Manager Session Manager instead of public SSH. Store static assets in S3 where appropriate. CloudWatch collects metrics/logs; SNS delivers alarm notifications.

## Prerequisites and cost guardrails
AWS sandbox account, CLI v2, Terraform, Git, basic Linux/HTTP/SQL. Set a budget alert first. ALB, NAT Gateway, EC2, RDS, storage, logs and data transfer can incur charges. Prefer a short lab window; NAT Gateways and Multi-AZ databases are often the largest costs.

## Build sequence
1. Draw CIDR plan and create VPC across two AZs: public, private-app and isolated-data subnets.
2. Create route tables; keep database subnets without internet routes. Decide whether NAT Gateway or VPC endpoints are appropriate for private outbound access.
3. Create security groups: ALB accepts HTTPS from intended clients; app accepts application traffic only from ALB SG; DB accepts its engine port only from app SG.
4. Create encrypted RDS subnet group and database with private accessibility, managed credentials where supported, backups and deletion protection for non-disposable environments.
5. Create launch template with current supported AMI, IMDSv2 required, encrypted root volume, SSM role and no embedded credentials.
6. Create Auto Scaling group across private subnets and attach to ALB target group. Configure health checks and scaling policy.
7. Configure TLS certificate in ACM and HTTPS listener. Add HTTP-to-HTTPS redirect.
8. Deploy application via user data or pipeline; use Secrets Manager/Parameter Store for runtime secrets.
9. Add CloudWatch dashboard, application logs, ALB 5xx/latency alarms, EC2 status checks and RDS alarms.
10. Test instance replacement, unhealthy target removal, database failover procedure and application recovery.

## Validation and evidence
Record Terraform version/provider lock, plan, apply output (redacted), ALB DNS response, target health, AZ distribution, database connectivity from app tier, alarm state and a timestamped failure-test report. Confirm the database is not publicly accessible and there is no world-open SSH/RDP rule.

## Cleanup
Back up any required data. Disable/delete alarms and log groups if no longer needed; delete ASG before launch template, ALB/listeners/target groups, RDS after explicit snapshot decision, networking resources and NAT Gateways. Verify billable resources are gone. Never run terraform destroy against a shared account/state.

## Further work
Add GitHub Actions OIDC deployment, blue/green or rolling release, WAF, centralized logs and a documented RTO/RPO. Mark production-verified only after repeatable tests and cleanup.