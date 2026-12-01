# AWS Cloud Fundamentals

## What is cloud computing?

Cloud computing provides on-demand access to compute, storage, networking and managed services over a network. Instead of buying and operating every server, teams provision capacity when needed and pay according to service pricing.

## Core concepts

- Region: a separate geographic AWS area.
- Availability Zone (AZ): an isolated location within a Region.
- Edge location: a point of presence used by services such as CloudFront.
- Shared responsibility: AWS secures the cloud infrastructure; customers secure their data, identities, configurations and workloads according to the service model.
- Elasticity: capacity can scale with demand.
- High availability: design across failure domains to reduce service interruption.

## Analogy

A Region is a city, AZs are separate campuses in that city, and a VPC is your private campus network. Subnets divide the campus into zones with different access rules.

## First account checklist

1. Protect the root user with MFA; do not use it for daily work.
2. Create an appropriate admin access path using IAM Identity Center or a controlled role.
3. Select a home Region deliberately.
4. Configure a billing budget and alerts.
5. Review service quotas and pricing before labs.
6. Enable CloudTrail for account activity and centralise logs where appropriate.

## Shared responsibility examples

| Area | AWS responsibility | Customer responsibility |
|---|---|---|
| EC2 | Physical facilities and host infrastructure | Guest OS, patches, IAM, applications and data |
| S3 | Storage infrastructure | Bucket policies, access, encryption choices, data classification |
| Lambda | Runtime infrastructure | Function code, permissions, secrets and event configuration |

## Hands-on exercise

Create an account safety checklist, identify your selected Region, configure a small budget alert, and use the AWS console to locate IAM, VPC, EC2, S3, CloudWatch and CloudTrail without creating billable resources.

## Interview questions

1. What is the difference between a Region and an AZ?
2. Explain the shared responsibility model using EC2 and S3.
3. What is elasticity, and how does it differ from scalability?
4. Why should production workloads use multiple AZs?
5. Why are budgets not the same as hard spending limits?

## Official references

- https://aws.amazon.com/about-aws/global-infrastructure/
- https://aws.amazon.com/compliance/shared-responsibility-model/
- https://docs.aws.amazon.com/accounts/latest/reference/welcome.html
