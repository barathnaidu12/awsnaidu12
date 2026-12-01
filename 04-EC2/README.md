# Amazon EC2 — Elastic Compute Cloud

## 1. Learning objectives

By the end, you should be able to choose an EC2 instance family, explain the launch lifecycle, connect securely, attach storage and an IAM role, inspect instance health, create an AMI, and deploy a small Linux web server.

Prerequisites: basic Linux, IP addresses, SSH, security groups, IAM roles and AWS Regions.

## 2. What is EC2?

Amazon Elastic Compute Cloud (EC2) provides virtual machines called instances. You select a machine image, CPU/memory/network capacity, storage, network placement and access controls. AWS operates the underlying physical infrastructure; you manage the guest operating system and software unless you use a more managed service.

An EC2 instance is not automatically public. Internet access depends on subnet routing, an internet gateway, public IPv4 or another reachable address, security-group rules, network ACLs and the operating system firewall.

## 3. Analogy — renting a computer

Think of EC2 as renting a configurable computer in an AWS data centre. The Amazon Machine Image (AMI) is the starting disk image, the instance type is its hardware size, EBS is its persistent disk, and a security group is its network firewall. Unlike a personal computer, the VM is provisioned through APIs and can be replaced or automated. The analogy does not mean the VM owns dedicated physical hardware.

## 4. Why use it?

Use EC2 when you need operating-system control, custom agents, legacy software, specialised compute, or workloads that do not fit a serverless/runtime platform.

Benefits: broad OS and instance choices, elastic capacity, integration with VPC/IAM/EBS/ELB/Auto Scaling, and automation through APIs.

Trade-offs: you remain responsible for patching, hardening, capacity planning, application availability and often backup configuration.

## 5. Core concepts

- **AMI:** template containing OS and launch configuration; can be AWS-provided, Marketplace, or custom.
- **Instance type:** compute/memory/network profile. Families include general purpose (T/M), compute optimised (C), memory optimised (R/X), storage optimised (I/D) and accelerated computing (P/G/Inf/Trn).
- **Instance state:** pending, running, stopping, stopped, shutting-down, terminated. Stopped instances generally retain EBS volumes; instance-store data is ephemeral.
- **EBS:** network-attached block storage with independent lifecycle options.
- **Instance store:** local ephemeral storage physically associated with the host; data is lost when the instance is stopped/terminated or host fails, depending on lifecycle.
- **Key pair:** SSH/RDP authentication material. Protect the private key; AWS does not retain a downloadable copy of your private key.
- **IAM instance profile:** delivers temporary role credentials to applications on the instance. Prefer this over static access keys.
- **User data:** launch-time bootstrap script; commonly runs as root on Linux. It is not a secret store.
- **Placement group:** controls placement strategy for cluster, partition or spread workloads.
- **Metadata service (IMDS):** instance-local endpoint for metadata and role credentials. Require IMDSv2 where possible.

## 6. Architecture

    Client → DNS / Load Balancer → Security Group → EC2 in subnet
                                                   ├─ IAM role → AWS APIs
                                                   ├─ EBS volume
                                                   └─ CloudWatch agent → Logs / Metrics

A public web tier normally sits in public subnets behind an ALB. Application instances can sit in private subnets and receive traffic only from the ALB security group. Database tiers should not be exposed directly to the internet.

## 7. Launch and request lifecycle

1. The EC2 API validates your launch request and permissions.
2. AWS selects capacity matching the instance type and placement constraints.
3. The selected AMI is used to initialise the root device; requested EBS volumes are attached.
4. The instance receives network interfaces and private addressing in the selected subnet.
5. User data and cloud-init may configure the operating system.
6. Instance status checks evaluate system and instance reachability.
7. Applications start and register with a target group if configured.
8. Stop, reboot, terminate and replacement operations have different data and billing consequences.

The EC2 control plane manages lifecycle operations; the guest OS and your application run inside the instance.

## 8. Choosing a purchase option

- On-Demand: flexible, no long-term commitment; useful for learning and variable workloads.
- Savings Plans: commitment to a consistent amount of eligible compute spend; understand term and payment options.
- Reserved Instances: billing discount/attributes for eligible usage; not a physical reservation in every case.
- Spot: spare capacity at a discount, but can be interrupted. Use for fault-tolerant batch or stateless workers.
- Dedicated Hosts/Instances: isolation and licensing/compliance use cases.
- Capacity Reservations: reserve capacity in a specific Availability Zone; charges may apply whether used or not.

Always compare current regional pricing and eligibility before committing.

## 9. Integrations

EC2 commonly integrates with VPC, IAM, EBS, EFS, S3, ALB/NLB, Auto Scaling, Route 53, Systems Manager, CloudWatch, CloudTrail, AWS Backup, KMS, Secrets Manager and ECR.

## 10. Console walkthrough: launch a safe Linux instance

1. Open EC2 in the intended Region and choose **Launch instance**.
2. Name it, select an Amazon Linux or Ubuntu AMI, and choose a small instance type eligible for your account.
3. Create/select a key pair and download the private key once.
4. Select a test VPC and subnet. Enable public IP only if you intentionally need direct internet access.
5. Create a security group. For SSH, restrict TCP 22 to your current trusted public IP; do not use 0.0.0.0/0.
6. Keep a modest encrypted EBS root volume. Review the summary and launch.
7. Wait for both status checks to pass. Connect using EC2 Instance Connect or SSH.
8. When finished, terminate the test instance and check whether any separately retained EBS volumes, snapshots, Elastic IPs or load balancers remain.

## 11. CLI operations

Configure a named profile and Region first. Replace placeholders; do not paste credentials into scripts.

    aws sts get-caller-identity --profile lab
    aws ec2 describe-instances --profile lab --region ap-south-1
    aws ec2 describe-instance-status --instance-ids i-REPLACE --include-all-instances --profile lab --region ap-south-1
    aws ec2 stop-instances --instance-ids i-REPLACE --profile lab --region ap-south-1
    aws ec2 start-instances --instance-ids i-REPLACE --profile lab --region ap-south-1
    aws ec2 terminate-instances --instance-ids i-REPLACE --profile lab --region ap-south-1

Verify state after every lifecycle operation with describe-instances. Termination is destructive; confirm the instance ID and backup requirements first.

## 12. Application example

A web application on EC2 should run under a dedicated OS user, bind only the required ports, use an instance role for AWS access, write logs to stdout or a managed log path, and be supervised by systemd or a container runtime. Do not embed AWS access keys in source code or user data.

## 13. Terraform example

This intentionally creates only a security group. Add an AMI, subnet, instance profile and EC2 resource only after reviewing your VPC design.

    resource "aws_security_group" "web" {
      name        = "web-lab"
      description = "Allow web traffic from a trusted CIDR"
      vpc_id      = var.vpc_id

      ingress {
        description = "HTTPS"
        from_port   = 443
        to_port     = 443
        protocol    = "tcp"
        cidr_blocks = [var.trusted_cidr]
      }

      egress {
        from_port   = 0
        to_port     = 0
        protocol    = "-1"
        cidr_blocks = ["0.0.0.0/0"]
      }
    }

Use variables, encrypted state storage, plan review and least-privilege IAM. Never commit terraform.tfstate or secrets.

## 14. End-to-end project: resilient web tier

Create an ALB in public subnets, an Auto Scaling group of EC2 instances in private subnets, a launch template with an instance role, and a target group health check. Store application artefacts in S3 or ECR. Send logs and metrics to CloudWatch. Test by terminating one instance and observing replacement and target health. Add a database only in private subnets.

## 15. Security

- Prefer Systems Manager Session Manager over opening SSH to the internet.
- Require IMDSv2; limit metadata hop count where appropriate.
- Attach a least-privilege IAM role; rotate/remove static credentials.
- Patch using Systems Manager Patch Manager or a controlled image pipeline.
- Encrypt EBS volumes and snapshots with KMS where required.
- Restrict security-group ingress to known sources and reference peer security groups for tier-to-tier traffic.
- Use approved AMIs, vulnerability scanning, CloudTrail and configuration monitoring.
- Protect private keys and never include secrets in user data or AMIs.

## 16. Monitoring and operations

Monitor CPUUtilization, network in/out, status-check failures, disk and memory via the CloudWatch Agent, application latency, error rate and target response. EC2 basic monitoring does not automatically provide every OS metric. Use Systems Manager Inventory, Patch Manager, Run Command and Session Manager for fleet operations.

## 17. Troubleshooting

1. **SSH timeout:** verify instance state, public route, public address, security-group ingress, NACL return traffic and OS firewall. Prefer Session Manager if configured.
2. **SSH permission denied:** check username for the AMI, key pair, private-key permissions and authorized_keys.
3. **No internet from private subnet:** check NAT gateway/instance, route table, DNS and egress rules.
4. **Status check failed:** inspect system status events, reachability, boot logs and underlying host events; recover or replace if appropriate.
5. **Application unreachable:** check process/listening port, host firewall, security group, target health and ALB listener/rules.
6. **IAM AccessDenied:** inspect attached instance profile, role trust, identity policy, permissions boundary, SCP and resource policy.
7. **Disk full:** use df -h and du, rotate logs, expand EBS safely and grow the filesystem.
8. **Unexpected bill:** inspect running instances, EBS volumes/snapshots, data transfer, NAT gateways, Elastic IPs and load balancers.

## 18. Availability, backup and recovery

Use multiple Availability Zones with an ALB and Auto Scaling group. Treat instances as replaceable; keep durable data on managed storage. Create tested AMIs or use image pipelines, snapshot EBS consistently, and use AWS Backup where suitable. A snapshot is not proof of recoverability—perform restore tests.

## 19. Cost and performance

Right-size using CPU, memory, network and application telemetry. Consider Graviton when software supports ARM. Use Spot for interruptible workloads and Savings Plans for stable usage. Stop idle development instances, but remember EBS and other resources may continue to incur charges. Avoid oversized instances and unnecessary cross-AZ/data transfer.

## 20. Interview questions and answers

**Q1. What is an AMI?** A reusable machine image used to launch instances, containing the OS and configured software/storage mapping.

**Q2. Security group vs NACL?** Security groups are stateful and attached to network interfaces; network ACLs are stateless subnet-level filters.

**Q3. Stop vs terminate?** Stop powers off an EBS-backed instance while retaining its root volume; terminate deletes the instance and normally deletes EBS volumes marked for deletion on termination.

**Q4. What is an instance profile?** A container that attaches an IAM role to an EC2 instance so applications obtain temporary credentials.

**Q5. Why use a launch template?** It standardises and versions instance launch settings for repeatable launches and Auto Scaling.

**Q6. What are status checks?** AWS system and instance reachability checks that help identify infrastructure or guest-level problems.

**Q7. When use Spot?** For workloads that tolerate interruption and can checkpoint, retry or distribute work.

**Q8. How do you avoid public SSH?** Use Systems Manager Session Manager with IAM controls and appropriate network connectivity.

## 21. Hands-on exercises

- Launch a Linux instance and connect without exposing SSH publicly using Session Manager.
- Attach an encrypted EBS data volume, format and mount it, then verify persistence after reboot.
- Create an instance role that can read one specific S3 bucket prefix.
- Install CloudWatch Agent and publish memory/disk metrics.
- Build a launch template and Auto Scaling group across two AZs.
- Terminate one instance and record replacement/health behaviour.

## 22. Production checklist and glossary

Checklist: private application subnets; least-privilege role; IMDSv2; encrypted volumes; patching; monitoring/alarms; backup/restore test; multi-AZ design; documented ownership; budget alerts; lifecycle cleanup.

Glossary: AMI = machine image; AZ = Availability Zone; EBS = Elastic Block Store; IMDS = Instance Metadata Service; ASG = Auto Scaling group; SG = security group; SSM = Systems Manager.

Official references: [EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/), [EC2 API Reference](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/), [EC2 pricing](https://aws.amazon.com/ec2/pricing/), [Systems Manager](https://docs.aws.amazon.com/systems-manager/).
