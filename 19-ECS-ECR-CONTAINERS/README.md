# Amazon ECS, ECR and Fargate

## Amazon ECS
ECS is a managed container orchestration service. Core objects are cluster, task definition, task, service, capacity provider and deployment configuration.

## Amazon ECR
ECR is a managed container image registry. Store immutable, scanned and versioned images; use lifecycle policies to clean old tags.

## Typical workflow
Build image → scan/test → push to ECR → task definition references image → ECS service maintains desired tasks → ALB routes traffic.

## CLI discovery
```bash
aws ecs list-clusters
aws ecs list-services --cluster YOUR_CLUSTER
aws ecs describe-services --cluster YOUR_CLUSTER --services YOUR_SERVICE
aws ecr describe-repositories
aws ecr describe-images --repository-name YOUR_REPOSITORY
```

## Console lab outline
Create an ECR repository, authenticate Docker using the documented ECR login flow, build/tag/push a small image, create an ECS cluster, register a task definition, create a service in private subnets and validate health through logs and target groups. Use a small disposable environment and remove cluster, service, task, ALB and repository when finished.

## Security and operations
Use task execution role for image pulls/log delivery and task role for application AWS API calls. Never bake credentials into images. Use private networking, image scanning, resource limits, health checks, log drivers and deployment circuit breakers.

## Troubleshooting
Check image URI/tag/architecture, ECR permissions, execution role, task stopped reason, subnet IP capacity, NAT/VPC endpoints, task security groups, container port mapping, health checks and CloudWatch logs.

Interview: ECS vs EKS; task role vs execution role; Fargate vs EC2 capacity; task vs service; rolling deployment; ECR lifecycle and image scanning.

Docs: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html and https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html
