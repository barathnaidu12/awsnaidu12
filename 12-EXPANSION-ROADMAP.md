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
