# AWS Cloud & DevOps Master Learning Repository

A practical beginner-to-production learning path for AWS Cloud, DevOps, SRE and platform engineering.

## Start here
1. Read [00-START-HERE/LEARNING-ROADMAP.md](00-START-HERE/LEARNING-ROADMAP.md).
2. Follow chapters in numerical order.
3. Every service chapter follows [the detailed chapter standard](templates/SERVICE-CHAPTER-TEMPLATE.md), modeled on the beginner-friendly teaching approach of [LWM-APIGateway](https://github.com/Iam-mithran/LWM-APIGateway).
4. Build portfolio projects in [14-PROJECTS](14-PROJECTS/README.md).

## Topics published
- Cloud fundamentals, AWS account safety, IAM and VPC networking
- EC2, S3, Lambda and API Gateway
- Elastic Load Balancing and Auto Scaling
- EBS and EFS storage
- RDS and DynamoDB databases
- ECS and ECR containers
- Route 53 and CloudFront
- SQS, SNS and EventBridge messaging
- Systems Manager, KMS and Secrets Manager
- Cost management foundations
- CloudWatch, Docker, Kubernetes/EKS, CI/CD, Terraform and security foundations
- Portfolio project blueprints

Prepare with the [AWS Cloud & DevOps Interview Questions and Answers](13-INTERVIEW-PREPARATION/AWS-CLOUD-DEVOPS-INTERVIEW-QA.md) bank, covering fundamentals, AWS services, DevOps tools and real-world troubleshooting scenarios.\n\nSee [12-EXPANSION-ROADMAP.md](12-EXPANSION-ROADMAP.md) for the next releases.

## Release 3 — platform and architecture
- [AWS Organizations and Control Tower](15-ORGANIZATIONS-CONTROL-TOWER/README.md)
- [Advanced VPC, Transit Gateway and PrivateLink](16-ADVANCED-VPC-TRANSIT-PRIVATE-LINK/README.md)
- [AWS Security Services](17-AWS-SECURITY-SERVICES/README.md)
- [CloudFormation and AWS CDK](18-CLOUDFORMATION-CDK/README.md)
- [CI/CD and GitHub Actions OIDC](19-CICD-GITHUB-OIDC/README.md)
- [AWS Backup, disaster recovery and multi-Region](20-BACKUP-DR-MULTIREGION/README.md)

## Documentation quality status
Earlier service pages were starter notes, not complete tutorials. They are being expanded service by service. The first expanded chapters are IAM, VPC Networking and API Gateway. EC2, S3 and all remaining service chapters are queued for the same standard; they are not marked complete until expanded and reviewed.\n\n## Chapter approach
Chapters combine plain-language explanations, analogies, architecture, console/CLI examples, IaC patterns where appropriate, security, monitoring, troubleshooting, interview preparation and hands-on exercises. Coverage is being expanded release by release; this is not an exhaustive encyclopedia of every AWS service.

## Learn safely
Use a dedicated learning account, enable MFA, apply least privilege, configure budget alerts, avoid exposing SSH/RDP to the world, never commit credentials, and delete billable lab resources after use. AWS prices, quotas, console labels and capabilities change; verify current details in official AWS documentation before production use.

## Reference style
The teaching style is inspired by [LWM-APIGateway](https://github.com/Iam-mithran/LWM-APIGateway), with a broader Cloud and DevOps curriculum.

## Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md).
