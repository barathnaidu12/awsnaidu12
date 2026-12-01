# Amazon ECS and ECR — Build, Store, Deploy and Operate Containers

## 1. Learning objectives
Build a container image, publish it to ECR, define an ECS task, run a service on Fargate or EC2, expose it safely through an ALB, configure secrets/logging/autoscaling and troubleshoot failed deployments. Prerequisites: Docker, Linux, IAM, VPC, security groups and HTTP.

## 2. What are ECS and ECR?
Amazon Elastic Container Service (ECS) is AWS's managed container orchestrator. Amazon Elastic Container Registry (ECR) is a managed registry for OCI/Docker container images and artefacts. ECS schedules and maintains tasks; ECR stores the images those tasks run. They integrate with IAM, VPC, CloudWatch, load balancing, Secrets Manager and CI/CD.

## 3. Container workflow
    Source code → Dockerfile → docker build
                              |
                         image scan
                              |
                         ECR repository
                              |
                     ECS task definition
                              |
                   ECS service / scheduler
                              |
                 Fargate or EC2 capacity
                              |
                       ALB / clients
Container image is immutable content identified by a digest. A tag is a human-friendly pointer and can be moved unless repository tag immutability is enabled. Prefer release tags tied to a commit and record the digest deployed to production.

## 4. ECS core concepts
- **Cluster:** logical grouping for services/tasks and capacity.
- **Task definition:** versioned blueprint containing container images, CPU/memory, ports, roles, environment, secrets, volumes, health checks and logging.
- **Task:** running copy of a task definition; may contain multiple tightly coupled containers.
- **Service:** maintains desired task count and manages deployments, health and optional load-balancer integration.
- **Capacity provider:** strategy for placing tasks on Fargate/Fargate Spot or EC2 capacity.
- **Task execution role:** permissions used by ECS agent/platform to pull images, send logs and retrieve configured secrets.
- **Task role:** permissions used by application code inside the container.
- **Service discovery:** mechanisms such as AWS Cloud Map for service-to-service name resolution.

## 5. Fargate vs EC2 launch type
Fargate removes host provisioning and patching responsibility; specify supported task CPU/memory and pay for allocated resources during task runtime. EC2 capacity gives control over instance types, host agents, specialised hardware and density, but you manage AMIs, node patching, scaling, capacity and host security. Fargate is not a universal replacement for EC2: evaluate workload requirements, platform constraints, GPU/special hardware, daemon needs and cost.

## 6. ECR repository design
Create a private repository per application or trust boundary. Enable image scanning appropriate to the account's current ECR scanning capabilities, configure lifecycle policies, restrict push/pull roles and consider tag immutability. Use encryption and repository policies where needed. Do not publish secrets inside image layers; removing a secret in a later layer does not remove it from prior image history.

## 7. Build and push an image
Authenticate with an AWS profile/role, build from a reviewed Dockerfile, tag with a release identifier and push:
    aws sts get-caller-identity
    aws ecr describe-repositories --region ap-south-1
    aws ecr get-login-password --region ap-south-1 | docker login --username AWS --password-stdin ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com
    docker build -t sample-api:1.0.0 .
    docker tag sample-api:1.0.0 ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/sample-api:1.0.0
    docker push ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/sample-api:1.0.0
    aws ecr describe-images --repository-name sample-api --region ap-south-1
Use a globally unique account/Region registry URI. In CI, use short-lived credentials and never echo login tokens.

## 8. Task definition design
Define:
- CPU/memory at task and container levels within supported combinations.
- Container image by immutable tag or digest.
- Port mappings and health checks.
- Non-root user, read-only root filesystem where possible, dropped Linux capabilities and resource limits.
- awslogs driver or supported log routing.
- Execution role and application task role separately.
- Secrets Manager/Parameter Store references rather than hard-coded secret values.
- Essential container behaviour and graceful shutdown.
Use environment variables for non-sensitive configuration; environment values may be visible to principals with task-definition/inspection permissions.

## 9. Console lab: deploy a Fargate service
1. Create an ECR private repository; enable scan and lifecycle policy.
2. Build and push a small stateless HTTP image.
3. Create an ECS cluster.
4. Create a task execution role and a separate least-privilege task role.
5. Create a task definition with CPU/memory, port, logs and health check.
6. Create a service using Fargate in private subnets across at least two AZs.
7. Add an ALB only if external or internal HTTP routing is required; use a target group and health check.
8. Verify desired/running task count, service events, logs and target health.
9. Deploy a new immutable image version and observe rolling deployment behaviour.
10. Clean up service, ALB, target groups, cluster and unused images after confirming nothing is needed.

## 10. Networking
Tasks in private subnets need outbound connectivity to retrieve images, send logs and retrieve secrets. Provide NAT or suitable VPC endpoints for ECR API/DKR, S3 layer access, CloudWatch Logs, Secrets Manager and other dependencies as required. Endpoint policies, DNS, security groups and routes must permit the flow. Restrict task ingress to the ALB security group; do not open container ports to the world by default.

## 11. Deployment strategies and scaling
ECS rolling deployments use minimum/maximum healthy percentages to control replacement. Deployment circuit breaker and rollback can help recover from failed deployments when configured. Blue/green deployment patterns can be implemented with supported CodeDeploy/ECS integrations. Configure service autoscaling based on CPU, memory, request count per target or a workload-specific metric. Set min/max capacity and account for startup time and downstream limits.

## 12. CLI operations
    aws ecs list-clusters --region ap-south-1
    aws ecs list-services --cluster CLUSTER_ARN --region ap-south-1
    aws ecs describe-services --cluster CLUSTER_ARN --services SERVICE_NAME --region ap-south-1
    aws ecs list-tasks --cluster CLUSTER_ARN --service-name SERVICE_NAME --region ap-south-1
    aws ecs describe-tasks --cluster CLUSTER_ARN --tasks TASK_ARN --region ap-south-1
    aws ecr describe-images --repository-name sample-api --region ap-south-1
Inspect stoppedReason, stopCode, container exitCode, service events and CloudWatch logs when diagnosing failures.

## 13. Terraform pattern
    resource "aws_ecr_repository" "api" {
      name                 = "sample-api"
      image_tag_mutability = "IMMUTABLE"
      image_scanning_configuration {
        scan_on_push = true
      }
    }

    resource "aws_ecs_cluster" "api" {
      name = "sample-api"
    }
A complete Terraform service needs task definition, IAM roles/policies, log group, networking, service, target group/listener if required, autoscaling and deployment settings. Pin provider versions, review plans and protect state.

## 14. Security
Use trusted base images, multi-stage builds, non-root execution, minimal packages, image scanning, immutable release tags, least-privilege execution/task roles, secret references and TLS. Keep task and host networks private where possible. Restrict ECR push permissions to CI roles; separate production deploy rights from developer read access. Rotate application secrets and rebuild images when base layers need security updates.

## 15. Monitoring and operations
Monitor desired/running/pending task counts, deployment failures, task restarts, CPU/memory, service events, container exit codes, ALB target health, request count/latency/5xx and application logs. Alert on sustained mismatch between desired and running tasks. Add application-level health and business metrics; infrastructure metrics alone do not prove the service works.

## 16. Troubleshooting
- **Cannot push image:** verify registry URI/account/Region, login token, ECR permissions and repository policy.
- **Image pull fails:** inspect execution role, image URI/digest, ECR endpoints, S3 layer access, DNS and task subnet egress.
- **Task stops immediately:** inspect stopped reason, exit code, command/entrypoint, architecture and application logs.
- **Task remains PENDING:** check capacity, Fargate CPU/memory combination, subnet IP exhaustion, placement constraints and quotas.
- **ALB target unhealthy:** confirm app listens on 0.0.0.0, container/target port, health path, success matcher and security groups.
- **Secret retrieval fails:** inspect execution role, secret ARN/Region, KMS decrypt permissions, endpoint and secret resource policy.
- **Logs absent:** check awslogs configuration, log group/Region, execution role and network access.
- **Deployment stuck:** inspect service events, minimum/maximum healthy percentages, capacity, health check and circuit breaker.
- **Application cannot call AWS API:** inspect task role, not execution role, plus resource policy and network.
- **Unexpected cost:** inspect Fargate runtime, EC2 capacity, ALB, NAT, ECR storage, logs and data transfer.

## 17. Availability and recovery
Run tasks across multiple AZs and maintain capacity headroom. Keep application containers stateless; store durable data in databases/object/file storage. Use deployment rollback and health checks. Back up external state and configuration; ECR image retention should preserve known-good releases. Test recovery from a bad image, unavailable AZ and downstream dependency failure.

## 18. Cost and performance
Costs include Fargate vCPU/memory/runtime or EC2 instances, ECR storage/scanning, ALB/NLB, NAT, logs, data transfer and supporting endpoints. Right-size task resources, tune autoscaling, use Spot for interruption-tolerant tasks, reduce image size/start time and apply lifecycle policies. Avoid deleting image versions required for rollback.

## 19. Interview questions and answers
**Q1. ECS vs EKS?** ECS is AWS-native orchestration; EKS is managed Kubernetes for teams needing Kubernetes APIs/ecosystem.

**Q2. Task vs service?** A task is a running task definition; a service maintains desired task count and manages deployments.

**Q3. Fargate vs EC2?** Fargate abstracts host operations; EC2 provides host control and capacity optimisation but adds management responsibility.

**Q4. Execution role vs task role?** Execution role supports ECS startup operations; task role grants permissions to application code.

**Q5. Tag vs digest?** A tag is a mutable or immutable reference; digest identifies exact image content.

**Q6. Why private subnets?** Reduce direct exposure and control ingress through a load balancer or internal service path.

**Q7. What is a deployment circuit breaker?** A service deployment feature that can detect failed deployments and optionally roll back.

**Q8. Why can an image pull fail even with correct IAM?** Network/DNS/endpoints, repository policy, Region, URI or S3 layer connectivity may still be wrong.

## 20. Hands-on exercises and production checklist
Exercises: build/push image; deploy Fargate service; add ALB and HTTPS; inject a secret; configure task role to read one S3 prefix; break health check and diagnose; enable autoscaling; deploy a new digest and roll back.

Checklist: immutable images; scanning; non-root; least privilege; secrets store; private networking; logs/metrics/alarms; health checks; deployment rollback; multi-AZ; autoscaling bounds; image retention; backup; cost alert.

## 21. Glossary and official references
- OCI: Open Container Initiative; ECR: Elastic Container Registry; ECS: Elastic Container Service; ALB: Application Load Balancer; OOM: out of memory.
- [ECS Developer Guide](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/)
- [ECR User Guide](https://docs.aws.amazon.com/AmazonECR/latest/userguide/)
- [Fargate](https://docs.aws.amazon.com/AmazonECS/latest/userguide/AWS_Fargate.html)
- [ECS pricing](https://aws.amazon.com/ecs/pricing/)
