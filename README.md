# AWS Cloud & DevOps Master Learning Repository

A practical beginner-to-production learning path for AWS Cloud, DevOps, SRE and platform engineering.

## Start here
1. Read [00-START-HERE/LEARNING-ROADMAP.md](00-START-HERE/LEARNING-ROADMAP.md).
2. Follow chapters in numerical order.
3. Use the [detailed service chapter standard](templates/SERVICE-CHAPTER-TEMPLATE.md), inspired by the teaching approach of [LWM-APIGateway](https://github.com/Iam-mithran/LWM-APIGateway).
4. Build portfolio projects in [14-PROJECTS](14-PROJECTS/README.md).

## Expanded chapters

The following chapters have been expanded with service-specific explanations, architecture, practical steps, CLI/SDK or IaC examples, security, monitoring, troubleshooting, interview questions and exercises. They are expanded learning guides, not a guarantee that every optional feature or AWS service is documented exhaustively.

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
- [CloudWatch, CloudTrail and X-Ray observability](08-MONITORING/README.md)
- [Route 53 and CloudFront](09-ROUTE53-CLOUDFRONT/README.md)
- [Kubernetes and EKS](10-KUBERNETES-EKS/README.md)
- [Systems Manager, KMS and Secrets](11-SSM-KMS-SECRETS-COST/README.md)
- [Terraform on AWS](12-TERRAFORM/README.md)
- [AWS Security Foundations](13-SECURITY/README.md)
- [DynamoDB deep dive](18-DYNAMODB-NOSQL/README.md)
- [SQS, SNS and EventBridge](22-MESSAGING-EVENTS/README.md)

## Remaining curriculum

Other repository chapters are still being expanded and reviewed. Planned coverage includes deeper AWS security services (GuardDuty, Inspector, Security Hub, Config, Macie, WAF and Shield), Organizations/Control Tower, advanced VPC/TGW/PrivateLink, CloudFormation/CDK, CI/CD with GitHub OIDC, backup/DR, cost management, deeper service-specific labs and production projects.

See [12-EXPANSION-ROADMAP.md](12-EXPANSION-ROADMAP.md) for the release plan. This repository aims to teach the most useful AWS Cloud and DevOps services; it is not a claim to document every AWS service.

## Interview preparation

Use the [AWS Cloud & DevOps Interview Questions and Answers](13-INTERVIEW-PREPARATION/AWS-CLOUD-DEVOPS-INTERVIEW-QA.md) bank alongside the service chapters.

## Learn safely

Use a dedicated learning account, enable MFA, apply least privilege, configure budget alerts, avoid exposing SSH/RDP to the world, never commit credentials, and delete billable lab resources after use. AWS prices, quotas, console labels and capabilities change; verify current details in official AWS documentation before production use.

## Reference style

The teaching approach is inspired by [LWM-APIGateway](https://github.com/Iam-mithran/LWM-APIGateway), with service-specific content for a broader AWS Cloud and DevOps curriculum.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).
