# Amazon ECS and ECR

## Purpose and components
ECS orchestrates containers; ECR stores container images. ECS runs tasks on Fargate or on EC2 capacity you manage.

- Cluster: logical grouping for workloads and capacity.
- Task definition: image, CPU/memory, ports, environment, secrets, roles and health checks.
- Task: running instance of a task definition.
- Service: maintains desired task count and integrates with deployments and load balancing.
- Task execution role: permits image pulls and log delivery.
- Task role: grants AWS permissions to the application process.
- ECR repository: private image registry with scanning and lifecycle controls.

## Practical workflow
1. Build a small stateless API container.
2. Create an ECR repository and authenticate with the AWS CLI.
3. Tag the image with a unique version or commit SHA; do not rely only on latest.
4. Push the image and verify the digest.
5. Create an ECS cluster and task definition with explicit CPU/memory, non-root user, health check and awslogs.
6. Inject secrets from Secrets Manager or Parameter Store at runtime.
7. Deploy an ECS service in private subnets; attach an ALB target group if HTTP ingress is required.
8. Verify rollout, health, logs and rollback.

~~~bash
aws ecr describe-repositories
aws ecs list-clusters
aws ecs list-services --cluster "$CLUSTER"
aws ecs describe-services --cluster "$CLUSTER" --services "$SERVICE"
aws ecs list-tasks --cluster "$CLUSTER"
~~~

Terraform starter:
~~~hcl
resource "aws_ecr_repository" "app" {
  name                 = "sample-api"
  image_tag_mutability = "IMMUTABLE"
  image_scanning_configuration { scan_on_push = true }
}

resource "aws_ecs_cluster" "app" {
  name = "sample-app"
}
~~~
A complete deployment also needs roles, task definition, networking, log group, service, target group and listener.

## Security
Separate execution and task roles. Use image scanning, immutable tags, lifecycle cleanup, private subnets, TLS, secrets injection, non-root containers and minimal base images. Avoid privileged mode and host mounts unless justified.

## Monitoring and troubleshooting
Monitor desired/running/pending tasks, deployment failures, CPU/memory, service events, ALB target health, task restarts and application logs. Diagnose image-pull errors (role, repository policy, network), stopped tasks (exit code, memory, health check), placement failures (capacity, subnet IPs) and ALB failures (port, path, security groups).

## Interview and exercises
Explain ECS vs EKS, Fargate vs EC2, task vs service, execution role vs task role, rolling vs blue/green deployment and ECR lifecycle policy. Deploy an API, break its health check, inspect stopped-task reasons and roll back to the prior image.
