# Project 3 — Containerized Microservices on Amazon ECS

## Outcome and architecture
Build two containerized services, publish immutable images to ECR and run them on ECS Fargate behind an Application Load Balancer. Include private subnets, service autoscaling, health checks, image scanning, deployment circuit breaker/rollback and centralized logs.

## Build sequence
1. Containerize a small API and a dependent service. Use multi-stage builds, non-root runtime user, minimal base image, pinned dependencies and health endpoint.
2. Create ECR repositories; enable image scanning where available and tag images with commit SHA. Do not deploy mutable latest tags in the release pipeline.
3. Create VPC subnets, ALB, target groups and security groups. Keep task ENIs private; allow task ingress only from ALB or required service peers.
4. Create ECS cluster, task execution role and separate task role. Execution role pulls images/writes logs; task role grants application API permissions.
5. Define task CPU/memory, container health checks, secrets references and awslogs configuration.
6. Deploy ECS services across multiple AZs with desired count >= 2 for HA demonstration. Configure target tracking scaling on a suitable metric.
7. Configure deployment circuit breaker with rollback and verify rolling deployment behaviour.
8. Build CI: test → build → scan → push SHA-tagged image → deploy → wait for steady state → smoke test. Use GitHub OIDC federation rather than stored AWS access keys.
9. Test bad image, failing health check, task replacement, scaling and rollback.

## Validation
Record image digest, task definition revision, service events, healthy targets, deployment result, scaling event, logs and smoke-test output. Review task role permissions and ensure no public task IP is required.

## Cost and cleanup
Fargate vCPU/memory, ALB hours/LCUs, NAT/data transfer, ECR storage and logs incur charges. Delete ECS services, cluster, ALB, target groups, task definitions as appropriate, ECR images/repositories, log groups and networking resources. Confirm no NAT Gateway or load balancer remains.