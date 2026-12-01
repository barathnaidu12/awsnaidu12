# Amazon EC2

## What it is
Amazon Elastic Compute Cloud provides resizable virtual servers. Choose an AMI, instance type, network placement, storage, IAM role and security controls.

## Architecture and lifecycle
Launch template → Auto Scaling group → EC2 instances → target group/load balancer. An instance receives a private IP in its subnet; public reachability also depends on routing, public addressing and security controls.

## Console lab
1. Open EC2 → Instances → Launch instances.
2. Select a current Amazon Linux AMI and a small eligible instance type.
3. Select a VPC/subnet and avoid public IP unless required.
4. Create or select a restrictive security group. Prefer Session Manager over public SSH.
5. Attach an IAM instance profile with minimum permissions.
6. Configure encrypted EBS storage and tags.
7. Launch, inspect status checks and connect securely.
8. Terminate the instance and remove unused volumes, snapshots and addresses.

## CLI
```bash
aws ec2 describe-instances
aws ec2 describe-instance-status
aws ec2 describe-images --owners amazon
```

## Terraform example
```hcl
resource "aws_instance" "example" {
  ami           = var.ami_id
  instance_type = "t3.micro"
  subnet_id     = var.private_subnet_id
  vpc_security_group_ids = [aws_security_group.app.id]
  iam_instance_profile = aws_iam_instance_profile.app.name
  root_block_device { encrypted = true }
  tags = { Name = "learning-ec2" }
}
```

Use a valid AMI for your Region and verify current pricing/eligibility. Add a tightly scoped security group and instance profile before applying.

## Operations
Monitor CPU, status checks, disk and memory (memory requires an agent/custom metric). Use CloudWatch, Systems Manager Patch Manager and inventory. Diagnose failed status checks, boot logs, IAM profile, routes, SG/NACL and disk exhaustion.

## Interview
Explain AMI vs instance type, EBS vs instance store, user data, placement groups, Spot vs On-Demand, and horizontal vs vertical scaling.

Official docs: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html
