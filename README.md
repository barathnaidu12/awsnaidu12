# AWS Cloud & DevOps Master Learning Repository

A practical beginner-to-production learning path for AWS Cloud, DevOps, SRE and platform engineering.

## Start here
1. Read [00-START-HERE/LEARNING-ROADMAP.md](00-START-HERE/LEARNING-ROADMAP.md).
2. Follow chapters in numerical order.
3. Use the [detailed service chapter standard](templates/SERVICE-CHAPTER-TEMPLATE.md), inspired by the teaching approach of [LWM-APIGateway](https://github.com/Iam-mithran/LWM-APIGateway).
4. Build portfolio projects in [14-PROJECTS](14-PROJECTS/README.md).

## Expanded chapters

These chapters have substantial practical guides with concepts, architecture, labs, CLI/IaC examples, security, operations, troubleshooting and interview preparation. They are learning chapters, not exhaustive documentation of every AWS feature.

- [IAM](02-IAM/README.md)
- [VPC Networking](03-VPC-NETWORKING/README.md)
- [EC2](04-EC2/README.md)
- [Elastic Load Balancing and Auto Scaling](05-ELB-AUTO-SCALING/README.md)
- [S3](05-S3-STORAGE/README.md)
- [EBS and EFS](06-EBS-EFS/README.md)
- [Lambda](06-LAMBDA/README.md)
- [API Gateway](07-API-GATEWAY/README.md)
- [RDS and DynamoDB overview](07-RDS-DYNAMODB/README.md)
- [ECS and ECR](08-ECS-ECR/README.md)
- [CloudWatch, CloudTrail and X-Ray](08-MONITORING/README.md)
- [Route 53 and CloudFront](09-ROUTE53-CLOUDFRONT/README.md)
- [Kubernetes and EKS](10-KUBERNETES-EKS/README.md)
- [Systems Manager, KMS and Secrets Manager](11-SSM-KMS-SECRETS-COST/README.md)
- [Terraform on AWS](12-TERRAFORM/README.md)
- [AWS Security Foundations](13-SECURITY/README.md)
- [Organizations and Control Tower](15-ORGANIZATIONS-CONTROL-TOWER/README.md)
- [Advanced VPC, Transit Gateway and PrivateLink](16-ADVANCED-VPC-TRANSIT-PRIVATE-LINK/README.md)
- [GuardDuty, Security Hub, Inspector, WAF, Shield and Config](17-AWS-SECURITY-SERVICES/README.md)
- [CloudFormation and AWS CDK](18-CLOUDFORMATION-CDK/README.md)
- [CI/CD and GitHub Actions OIDC](19-CICD-GITHUB-OIDC/README.md)
- [Backup, disaster recovery and multi-Region](20-BACKUP-DR-MULTIREGION/README.md)
- [Cost Management and FinOps](21-COST-MANAGEMENT/README.md)
- [DynamoDB deep dive](18-DYNAMODB-NOSQL/README.md)
- [SQS, SNS and EventBridge](22-MESSAGING-EVENTS/README.md)
- [Well-Architected Framework and architecture reviews](23-WELL-ARCHITECTED/README.md)

## Remaining work

The curriculum still needs a quality pass and deeper practical portfolio projects. Existing chapters may need additional labs, verified command output, diagrams, CI examples and service-specific production scenarios. This repository aims to cover the most useful AWS Cloud and DevOps services; it does not claim to document every AWS service.

See [12-EXPANSION-ROADMAP.md](12-EXPANSION-ROADMAP.md) for the release plan.

## Interview preparation

Use the [AWS Cloud & DevOps Interview Questions and Answers](13-INTERVIEW-PREPARATION/AWS-CLOUD-DEVOPS-INTERVIEW-QA.md) bank alongside service chapters.

## Learn safely

Use a dedicated learning account, enable MFA, apply least privilege, configure budget alerts, avoid exposing SSH/RDP to the world, never commit credentials, and delete billable lab resources after use. AWS prices, quotas, console labels and capabilities change; verify current details in official AWS documentation before production use.

## Reference style

The teaching approach is inspired by [LWM-APIGateway](https://github.com/Iam-mithran/LWM-APIGateway), with original service-specific content for a broader AWS Cloud and DevOps curriculum.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).


## Portfolio project guides

Seven hands-on project specifications are available in [14-PROJECTS](14-PROJECTS/README.md), covering highly available architecture, serverless, ECS, EKS, multi-account governance, backup/DR and FinOps. Their documentation is authored; deployments and runtime verification remain pending until sandbox evidence is recorded.
