# AWS Cloud & DevOps Learning Roadmap

## Recommended sequence

1. Cloud fundamentals: regions, Availability Zones, shared responsibility, pricing and account safety.
2. IAM: identities, roles, policies, trust relationships, MFA and least privilege.
3. VPC: CIDR, subnets, route tables, internet/NAT gateways, security groups, NACLs and endpoints.
4. Compute and storage: EC2, EBS, AMIs, S3, EFS and backup patterns.
5. Application services: load balancing, Auto Scaling, Route 53, CloudFront, Lambda and API Gateway.
6. Data services: RDS, DynamoDB, caching and data protection.
7. Containers: Docker, ECR, ECS and EKS.
8. Operations: CloudWatch, CloudTrail, Systems Manager, logs, alarms and incident response.
9. Delivery and IaC: Git, GitHub Actions, Jenkins, Terraform and CloudFormation.
10. Security and cost: KMS, Secrets Manager, security posture, budgets and cost optimisation.
11. Portfolio: deploy, monitor, secure, document and tear down complete workloads.

## How to study each service

Understand the problem first; draw the architecture; implement in the console; repeat with AWS CLI; automate with Terraform where suitable; test failure cases; review security and cost; then explain the design aloud.

## Weekly rhythm

- 3 days: concepts and architecture.
- 2 days: guided hands-on labs.
- 1 day: troubleshooting and interview questions.
- 1 day: review notes and publish a small portfolio improvement.

## Lab safety checklist

- Enable MFA and protect the root user.
- Prefer IAM roles and temporary credentials.
- Never commit credentials, private keys, .env files or Terraform state.
- Restrict inbound access to your own IP; prefer Systems Manager Session Manager.
- Set billing alerts and inspect pricing before creating resources.
- Tag lab resources and delete them after validating the result.
