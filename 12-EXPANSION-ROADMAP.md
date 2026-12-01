# Curriculum Expansion Roadmap

## Release 2 — core production services
- [x] Elastic Load Balancing and Auto Scaling
- [x] EBS and EFS
- [x] RDS and DynamoDB
- [x] ECS and ECR
- [x] Route 53 and CloudFront
- [x] SQS, SNS and EventBridge
- [x] Systems Manager, KMS and Secrets Manager
- [x] Cost management

## Release 3 — platform and architecture
- [x] AWS Organizations and Control Tower — [chapter](15-ORGANIZATIONS-CONTROL-TOWER/README.md)
- [x] Advanced VPC, Transit Gateway and PrivateLink — [chapter](16-ADVANCED-VPC-TRANSIT-PRIVATE-LINK/README.md)
- [x] GuardDuty, Security Hub, Inspector, WAF, Shield and Config — [chapter](17-AWS-SECURITY-SERVICES/README.md)
- [x] CloudFormation and AWS CDK — [chapter](18-CLOUDFORMATION-CDK/README.md)
- [x] CodePipeline, CodeBuild, CodeDeploy and GitHub Actions OIDC — [chapter](19-CICD-GITHUB-OIDC/README.md)
- [x] AWS Backup, disaster recovery and multi-Region architecture — [chapter](20-BACKUP-DR-MULTIREGION/README.md)
- [ ] Well-Architected Framework and architecture review exercises

## Release 4 — portfolio projects
- [ ] Highly available three-tier application
- [ ] Serverless order-processing platform
- [ ] Containerized microservices on ECS
- [ ] EKS platform with GitOps and observability
- [ ] Secure multi-account AWS landing zone
- [ ] Automated backup and disaster-recovery exercise
- [ ] Cost optimization report with measured before/after data

## Quality gates
Every chapter should include plain-language concepts, architecture, safe console labs, CLI examples, IaC where appropriate, security, observability, troubleshooting, interview preparation and hands-on exercises. Commands must mark placeholders; no credentials or private endpoints; destructive actions need warnings and cleanup steps. Verify current service limits, console labels and prices in official AWS documentation before production use.
