# AWS Cloud & DevOps Interview Questions and Answers

A practical interview bank for Cloud Engineer, AWS DevOps Engineer, SRE and Junior Platform Engineer roles. Answers are concise starting points: in an interview, explain the trade-off, give a real example, and describe how you would verify the result.

## How to use this bank
1. Answer each question aloud without reading.
2. Draw the architecture for scenario questions.
3. Add a command, metric or troubleshooting step to technical answers.
4. Practice the scenario section using a lab account.
5. Never claim production experience for a lab; describe it honestly as a project.

---

## 1. Cloud fundamentals

### Q1. What is cloud computing?
**Answer:** Cloud computing provides on-demand access to compute, storage, networking and managed services over a network, typically with usage-based pricing. It reduces the need to buy and operate all physical infrastructure, but customers still own configuration, security and cost decisions.

### Q2. What is the difference between a Region and an Availability Zone?
**Answer:** A Region is a separate geographic area. An Availability Zone (AZ) is an isolated location within a Region, made up of one or more data centres with independent power, networking and connectivity. Deploying across multiple AZs helps protect against an AZ-level failure.

### Q3. Explain the AWS shared responsibility model.
**Answer:** AWS is responsible for security *of* the cloud, such as physical facilities, hardware and foundational infrastructure. The customer is responsible for security *in* the cloud, including identity permissions, data, network configuration and workload settings. The exact split depends on the service: with EC2 the customer manages the guest OS; with a managed service AWS operates more of the underlying stack.

### Q4. What is high availability?
**Answer:** High availability is designing a system to remain usable despite component failures. Common techniques include multiple AZs, load balancing, health checks, automated replacement, redundancy, backups and tested recovery procedures. It does not mean zero downtime.

### Q5. What is scalability versus elasticity?
**Answer:** Scalability is the ability to handle increased or decreased workload by changing capacity. Elasticity is automatically or dynamically matching capacity to demand over time. Auto Scaling is one way to implement elasticity.

## 2. IAM and security

### Q6. What is IAM?
**Answer:** AWS Identity and Access Management controls who or what can access AWS resources and which actions they can perform. IAM uses identities, policies, roles, trust policies and other controls to enforce authorization.

### Q7. IAM user vs IAM role?
**Answer:** A user is a long-lived identity that can have credentials. A role is an assumable identity that provides temporary credentials to a trusted principal. Workloads and people should generally use roles and short-lived credentials rather than permanent access keys.

### Q8. What is a trust policy?
**Answer:** A role trust policy defines which principals may assume the role. The role's permissions policy separately defines what actions the assumed role can perform. Both the trust relationship and permission authorization must be correct.

### Q9. What is the principle of least privilege?
**Answer:** Grant only the actions, resources and conditions required for a task, and remove unnecessary access. Start narrow, use policy conditions where appropriate, review access and monitor usage. Avoid broad wildcard permissions in production.

### Q10. What is the difference between authentication and authorization?
**Answer:** Authentication establishes who or what the caller is. Authorization determines whether that identity is allowed to perform a particular action on a resource.

### Q11. How do you secure an AWS account?
**Answer:** Protect the root user, enable MFA, use IAM Identity Center or federated access where appropriate, require roles and temporary credentials, apply least privilege, enable CloudTrail, configure security monitoring, protect logs, set budgets and separate workloads into accounts where appropriate.

## 3. VPC and networking

### Q12. What is a VPC?
**Answer:** A Virtual Private Cloud is a logically isolated network in AWS where you define IP address ranges, subnets, routes and network controls for resources.

### Q13. Public subnet vs private subnet?
**Answer:** A subnet is public when its route table has a route to an Internet Gateway. A private subnet does not have a direct route to an Internet Gateway. A private subnet may use a NAT Gateway for outbound IPv4 internet access. Public IP assignment alone does not make a subnet public; routing and security controls matter.

### Q14. Internet Gateway vs NAT Gateway?
**Answer:** An Internet Gateway enables communication between a VPC and the internet for resources with suitable public addressing and routes. A NAT Gateway allows instances in private subnets to initiate outbound IPv4 connections without accepting unsolicited inbound internet connections. NAT Gateway is not a firewall and has cost and availability considerations.

### Q15. Security Group vs Network ACL?
**Answer:** Security groups are stateful controls attached to network interfaces/instances; response traffic is automatically allowed. Network ACLs are stateless subnet-level controls, so inbound and outbound rules must both permit the traffic. Security groups are usually the primary workload-level control.

### Q16. What happens when an EC2 instance in a private subnet needs internet access?
**Answer:** For IPv4 internet egress, the private subnet route table can send default traffic to a NAT Gateway in a public subnet. The public subnet routes to an Internet Gateway. The instance also needs appropriate DNS, security-group and NACL rules. For AWS service traffic, VPC endpoints may avoid NAT and keep traffic on AWS networking.

### Q17. What is VPC peering and what is a limitation?
**Answer:** VPC peering privately connects two VPCs using AWS networking. It is non-transitive: a peered VPC cannot automatically route through another peer to a third VPC. Overlapping CIDRs also prevent peering. Transit Gateway is often used for hub-and-spoke connectivity at scale.

### Q18. What is a VPC endpoint?
**Answer:** A VPC endpoint provides private connectivity from a VPC to supported AWS services or endpoint services without requiring an internet gateway, NAT device or public IP for that path. Gateway endpoints are available for services such as S3 and DynamoDB; interface endpoints use AWS PrivateLink.

## 4. EC2, storage and load balancing

### Q19. What is an AMI?
**Answer:** An Amazon Machine Image is a template used to launch EC2 instances. It includes information such as the OS image and block-device mappings. Teams use controlled, patched AMIs to make deployments repeatable.

### Q20. EBS vs instance store?
**Answer:** EBS is persistent block storage that exists independently of the instance lifecycle, subject to volume and configuration behavior. Instance store is physically attached host storage and is ephemeral; data can be lost when the instance stops, terminates or the underlying host fails. Use instance store only when its performance and ephemeral nature fit the workload.

### Q21. EBS vs EFS vs S3?
**Answer:** EBS is block storage commonly attached to EC2. EFS is shared managed file storage using NFS for multiple clients. S3 is object storage accessed through APIs. Choose based on access semantics, sharing, durability, performance and application requirements.

### Q22. What is an ALB and when would you use it?
**Answer:** An Application Load Balancer operates at Layer 7 for HTTP/HTTPS. It supports host- and path-based routing, listener rules and target groups, making it useful for web apps and microservices.

### Q23. ALB vs NLB?
**Answer:** ALB is Layer 7 and understands HTTP/HTTPS requests, enabling content-based routing. NLB is Layer 4 and handles TCP/UDP/TLS traffic with low latency and high throughput use cases. Select based on protocol, routing features, client requirements and performance needs.

### Q24. What is a target group health check?
**Answer:** It is a periodic probe used by a load balancer to determine whether a registered target is healthy enough to receive traffic. The protocol, port, path, expected response and thresholds must reflect application readiness, not merely whether the process exists.

### Q25. What is an Auto Scaling group?
**Answer:** An Auto Scaling group manages a fleet of EC2 instances using a launch template and minimum, desired and maximum capacity. It can replace unhealthy instances and adjust capacity based on policies or schedules.

### Q26. Target tracking vs step scaling?
**Answer:** Target tracking adjusts capacity to maintain a metric near a target, such as average CPU utilization. Step scaling applies different scaling adjustments based on alarm breach ranges. Target tracking is often simpler for common load patterns; step scaling is useful when explicit threshold-based actions are needed.

## 5. S3 and databases

### Q27. What is an S3 bucket policy?
**Answer:** A bucket policy is a resource-based JSON policy attached to an S3 bucket. It can grant or deny access to principals and enforce conditions such as TLS usage or access through a specific VPC endpoint. Identity policies and other controls may also affect the final decision.

### Q28. How do you secure an S3 bucket?
**Answer:** Block public access unless public hosting is explicitly required, use least-privilege IAM and bucket policies, enable encryption, use TLS, consider versioning and lifecycle rules, log access where appropriate, and use Object Lock when immutable retention is required. Review access points and cross-account access carefully.

### Q29. What is S3 versioning?
**Answer:** Versioning stores multiple variants of an object under the same key. It helps recover from accidental overwrite or deletion, but it is not a complete backup strategy by itself; lifecycle, replication, retention and recovery testing still matter.

### Q30. RDS Multi-AZ vs read replica?
**Answer:** Multi-AZ is primarily for availability and failover. A read replica is primarily for read scaling and replication use cases. They solve different problems, and exact options and behavior depend on the database engine and deployment mode.

### Q31. RDS vs DynamoDB?
**Answer:** RDS is relational and supports SQL, joins and relational constraints. DynamoDB is a managed key-value/document database where table keys and indexes should be designed around known access patterns. Choose based on data model, query patterns, consistency, scale and operational needs.

### Q32. What is a DynamoDB hot partition?
**Answer:** A hot partition occurs when a disproportionate share of requests targets the same partition key or key range, creating uneven load and throttling. Design keys with sufficient cardinality and distribute traffic; use write sharding or a revised access pattern when appropriate.

## 6. Serverless and API services

### Q33. What is AWS Lambda?
**Answer:** Lambda runs code in response to events without the customer managing servers. AWS manages the execution infrastructure; the customer configures code, runtime, permissions, memory, timeout, concurrency and integrations.

### Q34. What can cause Lambda cold starts?
**Answer:** A cold start occurs when Lambda initializes a new execution environment, including runtime and application initialization. Package size, runtime, dependencies, VPC networking configuration and initialization work can affect latency. Provisioned concurrency can reduce cold-start impact for latency-sensitive workloads, with additional cost.

### Q35. API Gateway vs Application Load Balancer?
**Answer:** API Gateway is a managed API front door with API-specific features such as authorization, throttling, request/response transformations and API lifecycle controls. ALB distributes HTTP/HTTPS traffic to targets and supports Layer 7 routing. The best choice depends on API requirements, integrations, traffic patterns and cost.

### Q36. How do you secure a Lambda function?
**Answer:** Give it a least-privilege execution role, validate input, store secrets outside code, encrypt sensitive data, set reserved concurrency where needed, configure timeouts and retries, protect event sources and monitor logs/errors. Avoid putting credentials in environment variables unless using an appropriate secret-management pattern.

## 7. Containers and Kubernetes

### Q37. Docker image vs container?
**Answer:** An image is an immutable packaged template containing application code and dependencies. A container is a running or stopped instance created from an image with its own process and runtime configuration.

### Q38. ECS vs EKS?
**Answer:** ECS is AWS's container orchestration service with AWS-native concepts and simpler operational overhead for many workloads. EKS is managed Kubernetes control plane and is useful when Kubernetes APIs, ecosystem tooling or portability are requirements. EKS still requires significant cluster and workload operations.

### Q39. Fargate vs EC2 launch type?
**Answer:** Fargate provides serverless compute for supported containers so you do not manage worker instances. EC2 capacity gives more control over instance types, host configuration and capacity management, but you operate and patch the hosts.

### Q40. What is the difference between an ECS task execution role and task role?
**Answer:** The execution role is used by ECS/Fargate infrastructure for actions such as pulling images and publishing logs. The task role provides AWS permissions to application code running inside the task. Separate them to reduce privilege.

### Q41. What is a Kubernetes Deployment?
**Answer:** A Deployment manages ReplicaSets and maintains a desired number of Pods for stateless workloads. It supports declarative updates and rollbacks. Stateful workloads may require StatefulSets or other controllers.

### Q42. How would you troubleshoot a Pod stuck in Pending?
**Answer:** Run kubectl describe pod and inspect events. Check node capacity, CPU/memory requests, taints and tolerations, node selectors/affinity, PVC binding, quotas and scheduling constraints. Then verify whether the cluster has enough nodes or autoscaler capacity.

## 8. Monitoring, audit and operations

### Q43. CloudWatch vs CloudTrail?
**Answer:** CloudWatch collects metrics, logs and events for monitoring, alerting and operational visibility. CloudTrail records AWS API activity for auditing and investigation. They complement each other: CloudTrail can help answer who made an API change; CloudWatch can show the workload impact.

### Q44. What is a CloudWatch alarm?
**Answer:** An alarm evaluates a metric or metric expression against a threshold or anomaly condition over evaluation periods and can trigger configured actions. Good alarms are actionable and include clear ownership and runbooks.

### Q45. What is Systems Manager Session Manager?
**Answer:** Session Manager provides controlled interactive access to managed instances without requiring inbound SSH or bastion hosts. It requires a functioning SSM Agent, appropriate IAM permissions and connectivity to Systems Manager endpoints. Session logging can support auditing.

### Q46. What is infrastructure as code?
**Answer:** Infrastructure as code defines infrastructure in version-controlled files so it can be reviewed, tested, repeated and tracked. Terraform and CloudFormation are common examples. State, secrets, drift and change review must be handled carefully.

## 9. Messaging and security services

### Q47. SQS vs SNS vs EventBridge?
**Answer:** SQS is a queue for asynchronous work distribution. SNS is pub/sub fan-out to multiple subscribers. EventBridge is an event bus with rules for routing events between services and applications. They can be combined, for example SNS fan-out to independent SQS worker queues.

### Q48. What is a dead-letter queue?
**Answer:** A DLQ stores messages that could not be processed successfully after configured receives or retries. It isolates poison messages for inspection and controlled redrive. A DLQ needs monitoring and an operational owner; it should not become an ignored message graveyard.

### Q49. What is idempotency and why is it important?
**Answer:** An operation is idempotent when repeating it has the same intended effect as performing it once. Distributed systems can retry or redeliver work, so consumers should use idempotency keys, conditional writes or deduplication to avoid duplicate charges, orders or side effects.

### Q50. KMS vs Secrets Manager?
**Answer:** KMS manages cryptographic keys and cryptographic operations. Secrets Manager stores and manages secret values such as database credentials and can support rotation. Secrets Manager may use KMS for encryption at rest; they solve related but different problems.

### Q51. GuardDuty vs Security Hub?
**Answer:** GuardDuty is a threat-detection service that analyzes supported data sources for suspicious activity. Security Hub aggregates and prioritizes security findings and posture checks from integrated services and standards. They are complementary, not interchangeable.

## 10. CI/CD and Terraform

### Q52. What are the stages of a CI/CD pipeline?
**Answer:** A common pipeline includes source checkout, dependency installation, linting, unit tests, security and dependency scans, build, artifact/image creation, deployment to a test environment, validation and controlled promotion to production. Add approvals and rollback mechanisms appropriate to risk.

### Q53. How can GitHub Actions access AWS without long-lived access keys?
**Answer:** Configure GitHub's OpenID Connect (OIDC) identity provider in AWS, create an IAM role with a narrowly scoped trust policy that restricts repository, branch or environment claims, and configure the workflow to request an OIDC token and assume the role. Avoid storing permanent AWS access keys in repository secrets.

### Q54. What is Terraform state?
**Answer:** Terraform state maps configuration resources to real infrastructure objects and stores metadata needed to plan changes. Use a protected remote backend with locking where supported, encryption, access control, backups and careful handling of sensitive values. Never commit state files to a public repository.

### Q55. Terraform plan vs apply?
**Answer:** Plan calculates and displays proposed changes without applying them. Apply executes the approved plan or creates a new plan and applies it. Review plans, especially replacements and destructive changes, before applying to shared or production environments.

### Q56. What is Terraform drift?
**Answer:** Drift is a difference between the configuration/state expectation and the real infrastructure, often caused by manual changes or external automation. Run plan/refresh-aware workflows, investigate why the change happened, then reconcile configuration and infrastructure deliberately.

### Q57. Terraform module vs workspace?
**Answer:** A module is a reusable collection of Terraform configuration. A workspace provides a separate state instance for the same configuration. Workspaces are not automatically a substitute for strong environment isolation, separate credentials, accounts or backends.

## 11. Scenario-based interview questions

### Q58. A website hosted on EC2 is not reachable. How do you troubleshoot?
**Answer:** Work from outside inward: confirm DNS resolves correctly; check load balancer listener and target health; inspect security groups and NACLs; verify subnet route tables and Internet/NAT Gateway paths; confirm the instance is running; check the service process, listening address and port; inspect OS firewall and application logs. Use curl, ss, dig and AWS target-health/describe commands. Change one thing at a time and verify.

### Q59. EC2 in a private subnet cannot download OS updates. What do you check?
**Answer:** Confirm the private route table has a default route to a healthy NAT Gateway for IPv4 internet egress, and that the NAT Gateway is in a public subnet with a route to an Internet Gateway. Check NACLs, security-group egress, DNS and NAT subnet IP availability. If the traffic is to AWS services, consider VPC endpoints instead.

### Q60. An ALB reports targets as unhealthy. What is your process?
**Answer:** Read the target health reason code. Verify the health-check protocol, port, path and expected response; confirm the application listens on the expected interface/port; check instance security-group ingress from the ALB security group, NACLs and routes; inspect app logs and test the endpoint locally and from the VPC. Do not simply widen security rules without evidence.

### Q61. A deployment succeeded but users receive HTTP 502 or 503 errors. What do you investigate?
**Answer:** Check ALB target health and response metrics, application logs, deployment events, container exit codes, listener and target-group port/protocol, timeouts and capacity. For 502, investigate invalid or prematurely closed upstream responses and protocol mismatch. For 503, check whether healthy targets are available or the service is overloaded. Compare the timeline with deployment and scaling events.

### Q62. AWS costs suddenly increase. What do you do?
**Answer:** Use Cost Explorer to identify the account, Region, service and usage type driving the increase. Check recent deployments and resource changes, data transfer, NAT Gateway, logs, snapshots, unattached volumes, idle load balancers and autoscaling. Contain unexpected spend safely, notify owners, preserve evidence and add budgets/alerts and cost allocation tags. Do not delete production resources blindly.

### Q63. An IAM user receives AccessDenied. How do you troubleshoot?
**Answer:** Identify the exact principal, action, resource and request context. Check identity policies, resource policies, permission boundaries, session policies, SCPs, explicit denies, trust policies, KMS key policies and conditions. Use CloudTrail for the API event and the IAM policy simulator where suitable. Fix only the missing authorization path with least privilege.

### Q64. An application is creating duplicate orders when messages retry. How do you fix it?
**Answer:** Make the consumer idempotent. Require a unique order or idempotency key, persist processing status with a conditional write or transaction, and return the prior result when the same key is seen again. Configure retries and DLQs, but do not assume queue delivery is exactly once.

### Q65. How would you design a highly available three-tier application on AWS?
**Answer:** Use public subnets for an internet-facing ALB across at least two AZs, private application subnets for an Auto Scaling or container tier, and isolated private database subnets for a Multi-AZ relational database or suitable data service. Use security-group references between tiers, Secrets Manager, KMS encryption, CloudWatch, CloudTrail, backups and tested recovery. Add CloudFront/WAF if the public web threat and content-delivery requirements justify them.

### Q66. A Terraform apply wants to replace a production database. What do you do?
**Answer:** Stop and do not approve the change. Inspect the plan and resource attributes causing replacement, review provider/schema changes and configuration differences, check state and lifecycle settings, and involve the service owner. Confirm backup/restore and migration strategy in a non-production environment. Apply only after an approved change plan and recovery path exist.

### Q67. How do you respond to a suspected compromised AWS access key?
**Answer:** Follow the incident response process: identify the key and principal, preserve CloudTrail and relevant evidence, disable or deactivate the credential promptly with the incident owner, rotate/revoke related secrets, inspect recent API activity and persistence mechanisms, contain affected resources, and restore from trusted configuration. Determine the exposure path and add controls to prevent recurrence.

### Q68. An EKS Pod cannot pull an image from ECR. What do you check?
**Answer:** Inspect Pod events and image-pull error details. Verify image URI, tag/digest, repository existence and Region, node or Fargate execution identity permissions, ECR repository policy, network/DNS reachability and required endpoints/NAT. Distinguish authentication failures from missing image tags and connectivity failures.

---

## 12. Practical command checklist

Use these as diagnostic starting points; replace placeholders and ensure the caller has the required permissions.

~~~bash
# Identity and Region
aws sts get-caller-identity
aws configure list

# EC2 and networking
aws ec2 describe-instances
aws ec2 describe-vpcs
aws ec2 describe-subnets
aws ec2 describe-route-tables
aws ec2 describe-security-groups

# Load balancer and Auto Scaling
aws elbv2 describe-target-health --target-group-arn "$TG_ARN"
aws autoscaling describe-auto-scaling-groups

# S3 and databases
aws s3api get-bucket-location --bucket "$BUCKET"
aws rds describe-db-instances
aws dynamodb list-tables

# Containers and operations
aws ecs list-clusters
aws eks list-clusters
aws ssm describe-instance-information

# Audit and monitoring
aws cloudtrail lookup-events --max-results 10
aws cloudwatch describe-alarms
~~~

## 13. Interview answer framework

For design and troubleshooting questions, structure your answer:
1. **Clarify:** workload, users, availability, latency, security and budget requirements.
2. **Design:** describe components and traffic/data flow.
3. **Secure:** identity, network boundaries, encryption and secrets.
4. **Operate:** metrics, logs, alerts, backups and on-call ownership.
5. **Recover:** failure modes, rollback and tested recovery objectives.
6. **Trade-offs:** explain why you chose this design over alternatives.

## Official documentation
- [AWS Documentation](https://docs.aws.amazon.com/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [AWS CLI Command Reference](https://docs.aws.amazon.com/cli/latest/)
- [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)

Service behavior, limits, pricing and console labels change. Verify current official documentation before using answers as production implementation guidance.
