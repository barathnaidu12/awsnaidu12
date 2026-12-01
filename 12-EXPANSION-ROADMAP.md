# Curriculum Expansion Roadmap

## Release 2 — core production services
- [x] Elastic Load Balancing and Auto Scaling
- [x] EBS and EFS — [chapter](06-EBS-EFS/README.md)
- [x] RDS and DynamoDB — [chapter](07-RDS-DYNAMODB/README.md)
- [x] ECS and ECR — [chapter](08-ECS-ECR/README.md)
- [x] Route 53 and CloudFront — [chapter](09-ROUTE53-CLOUDFRONT/README.md)
- [x] SQS, SNS and EventBridge — [chapter](22-MESSAGING-EVENTS/README.md)
- [x] Systems Manager, KMS and Secrets Manager — [chapter](11-SSM-KMS-SECRETS-COST/README.md)
- [x] Cost management and FinOps — [chapter](21-COST-MANAGEMENT/README.md)

## Release 3 — platform, governance and architecture
- [x] AWS Organizations and Control Tower — [chapter](15-ORGANIZATIONS-CONTROL-TOWER/README.md)
- [x] Advanced VPC, Transit Gateway and PrivateLink — [chapter](16-ADVANCED-VPC-TRANSIT-PRIVATE-LINK/README.md)
- [x] GuardDuty, Security Hub, Inspector, WAF, Shield and Config — [chapter](17-AWS-SECURITY-SERVICES/README.md)
- [x] CloudFormation and AWS CDK — [chapter](18-CLOUDFORMATION-CDK/README.md)
- [x] CodePipeline, CodeBuild, CodeDeploy and GitHub Actions OIDC — [chapter](19-CICD-GITHUB-OIDC/README.md)
- [x] AWS Backup, disaster recovery and multi-Region architecture — [chapter](20-BACKUP-DR-MULTIREGION/README.md)
- [x] AWS Well-Architected Framework and review exercises — [chapter](23-WELL-ARCHITECTED/README.md)

## Release 4 — portfolio projects (still to build and verify)
- [ ] Highly available three-tier application with IaC, CI/CD and monitoring
- [ ] Serverless order-processing platform using API Gateway, Lambda, DynamoDB and queues
- [ ] Containerized microservices on ECS with ECR, ALB, autoscaling and deployment rollback
- [ ] EKS platform with GitOps, workload identity and observability
- [ ] Secure multi-account landing zone with central logging and delegated security
- [ ] Automated backup and disaster-recovery exercise with measured RPO/RTO
- [ ] Cost optimisation report with measured before/after data

## Quality gates
Every chapter should include plain-language concepts, architecture, safe console labs, CLI examples, IaC where appropriate, security, observability, troubleshooting, interview preparation and hands-on exercises. Commands must mark placeholders; no credentials or private endpoints; destructive actions need warnings and cleanup steps. Verify current service limits, console labels and prices in official AWS documentation before production use.

## Completion policy
A chapter is marked expanded when substantive learning content exists. It is not considered production-verified until examples are tested in a sandbox, links and commands are checked, and cleanup is confirmed. Portfolio projects remain incomplete until deployed, tested and documented with evidence.


## Release 4 status update — project guides authored

All seven project build guides have been added under 14-PROJECTS. The checkboxes above intentionally remain incomplete: authoring a build guide is not deployment, testing or production verification.

Suggested verification sequence:
1. Start with the three-tier project in a disposable account; validate networking and IAM before deploying billable resources.
2. Run the serverless and ECS projects next; capture duplicate/retry and rollback tests.
3. Build the EKS platform only after estimating cluster, node, load-balancer and NAT costs.
4. Perform landing-zone work only in a dedicated disposable organization.
5. Run the backup/DR restore and FinOps before/after measurement with timestamped evidence.
6. Add evidence links and mark a project complete only after teardown and bill review.

## Verification ledger

| Area | Documentation status | Runtime verification |
|---|---|---|
| EBS/EFS | Expanded with device discovery, UUID mount, restore validation and EFS diagnostics | Not yet executed in sandbox |
| Organizations/Control Tower | Expanded with SCP lifecycle, governance evidence and drift runbook | Not yet executed in disposable organization |
| Advanced networking | Expanded with packet-path worksheet, segmentation and rollback planning | Not yet executed in sandbox |
| Seven portfolio projects | Build guides authored | Deployments/tests/evidence still pending |
| CLI/Terraform | Examples documented and validation commands included | No claim of end-to-end command execution |
| Diagrams/links/security/cleanup | Review guidance included | Requires systematic link and implementation audit |

