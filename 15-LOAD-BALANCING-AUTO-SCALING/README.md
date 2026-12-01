# Elastic Load Balancing and Auto Scaling

## Purpose
Elastic Load Balancing distributes incoming traffic across healthy targets. EC2 Auto Scaling maintains desired compute capacity and can replace unhealthy instances or scale in/out against policies.

## Architecture
Client → Route 53 → Application/Network Load Balancer → target group → EC2 instances across AZs. An Auto Scaling group owns instance lifecycle; its scaling policies respond to metrics or schedules.

## Console lab
1. Create a target group for HTTP instances and configure a health-check path.
2. Create an Application Load Balancer in at least two public subnets.
3. Attach a security group allowing the intended listener port from the intended client ranges.
4. Create a launch template with an AMI, instance profile, encrypted root volume and private subnet configuration.
5. Create an Auto Scaling group across at least two AZs and attach the target group.
6. Set minimum, desired and maximum capacity conservatively.
7. Validate target health and test an instance replacement in a disposable environment.
8. Delete the ASG, load balancer, target group and launch template after the lab.

## CLI
```bash
aws elbv2 describe-load-balancers
aws elbv2 describe-target-groups
aws elbv2 describe-target-health --target-group-arn YOUR_TARGET_GROUP_ARN
aws autoscaling describe-auto-scaling-groups
```

## Terraform pattern
Use `aws_lb`, `aws_lb_target_group`, `aws_lb_listener`, `aws_launch_template` and `aws_autoscaling_group`. Ensure subnets span AZs, health checks match the application and scaling limits reflect budget.

## Monitoring and troubleshooting
Watch HealthyHostCount, UnHealthyHostCount, TargetResponseTime, request count, HTTP errors, ASG desired/in-service capacity and scaling activities. Check listener rules, target port, health-check path, SG references, app binding address, AZ coverage and deregistration delay.

## Interview
ALB vs NLB vs Gateway Load Balancer; target group health checks; cross-zone load balancing; launch template vs launch configuration; target tracking vs step scaling; cooldown/warmup.

Docs: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html and https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html
