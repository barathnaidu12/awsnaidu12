# AWS Cloud & DevOps Learning Roadmap

## Recommended sequence

1. Cloud fundamentals: Regions, Availability Zones, shared responsibility, pricing and account safety.
2. IAM: users, roles, policies, trust relationships, MFA and least privilege.
3. VPC networking: CIDR, subnets, route tables, IGW, NAT, security groups, NACLs and endpoints.
4. Compute and storage: EC2, EBS, EFS, S3, AMIs and backup patterns.
5. Traffic and scale: ELB, target groups, health checks, Auto Scaling and launch templates.
6. Application and data: RDS, DynamoDB, Lambda, API Gateway and caching concepts.
7. Containers: Docker, ECR, ECS and EKS.
8. DNS and edge: Route 53, CloudFront, TLS certificates and WAF concepts.
9. Operations: CloudWatch, CloudTrail, Systems Manager, logs, alarms and incident response.
10. Messaging: SQS, SNS, EventBridge, retries, DLQs and idempotency.
11. Security: KMS, Secrets Manager, Parameter Store, detection and governance.
12. Delivery and IaC: Git, GitHub Actions, Jenkins, Terraform and CloudFormation.
13. Cost management: Budgets, Cost Explorer, tagging, rightsizing and commitment options.
14. Portfolio: deploy, monitor, secure, document and tear down complete workloads.

## How to study each service

Understand the problem first; draw the architecture; implement in the console; repeat with AWS CLI; automate with Terraform or CloudFormation where suitable; test failure cases; review security and cost; then explain the design aloud.

## Weekly rhythm
- 3 days: concepts and architecture.
- 2 days: guided hands-on labs.
- 1 day: troubleshooting and interview questions.
- 1 day: review notes and publish a portfolio improvement.

## Lab safety checklist
- Enable MFA and protect the root user.
- Prefer IAM roles and temporary credentials.
- Never commit credentials, private keys, .env files or Terraform state.
- Restrict inbound access to your own IP; prefer Systems Manager Session Manager.
- Set billing alerts and inspect pricing before creating resources.
- Tag lab resources and delete them after validating the result.
