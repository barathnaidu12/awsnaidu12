# Elastic Load Balancing and Auto Scaling

## Purpose and architecture
Elastic Load Balancing distributes incoming traffic across healthy targets. EC2 Auto Scaling maintains a desired fleet size and replaces unhealthy instances. Together they support horizontal scaling and availability.

## Service choices
- Application Load Balancer (ALB): HTTP/HTTPS routing by host, path and headers; useful for web applications and microservices.
- Network Load Balancer (NLB): Layer 4 TCP/UDP/TLS workloads and high-performance network paths.
- Gateway Load Balancer: inserts and scales virtual network appliances.
- Target groups define target type, protocol, port and health checks.
- Auto Scaling groups use launch templates, subnets, min/desired/max capacity and scaling policies.

## Request flow
DNS resolves the application name to the load balancer. A listener evaluates rules and forwards to a target group. Health checks exclude unhealthy targets. CloudWatch metrics and scaling policies adjust the Auto Scaling group.

## Console lab
1. Create a launch template using a maintained Amazon Linux AMI.
2. Use an instance profile with only the permissions the application needs.
3. Put instances in private subnets across at least two Availability Zones.
4. Create an ALB in public subnets if public access is required.
5. Permit application ingress to instances only from the ALB security group.
6. Create a target group with a meaningful health endpoint such as /health.
7. Add an HTTPS listener using an ACM certificate; redirect HTTP to HTTPS.
8. Attach the target group to an Auto Scaling group and configure ELB health checks.
9. Start with conservative capacity limits and a target-tracking policy.
10. Test health replacement and scaling, then delete billable lab resources.

## CLI inspection
~~~bash
aws elbv2 describe-load-balancers
aws elbv2 describe-target-groups
aws elbv2 describe-target-health --target-group-arn "$TG_ARN"
aws autoscaling describe-auto-scaling-groups
aws autoscaling describe-scaling-activities --auto-scaling-group-name "$ASG"
~~~

## Terraform starter
~~~hcl
resource "aws_lb" "app" {
  name               = "app-alb"
  load_balancer_type = "application"
  internal           = false
  subnets            = var.public_subnet_ids
  security_groups    = [aws_security_group.alb.id]
}

resource "aws_lb_target_group" "app" {
  name     = "app-targets"
  port     = 8080
  protocol = "HTTP"
  vpc_id   = var.vpc_id
  health_check {
    path = "/health"
  }
}
~~~
Add listener, launch template and Auto Scaling resources; pin provider versions and review terraform plan before apply.

## Security and monitoring
Keep application instances private, restrict ingress to the ALB security group, use TLS and least-privilege instance roles, and deploy across AZs. Monitor healthy/unhealthy host count, target response time, 4xx/5xx, request count, ASG capacity and scaling activities.

## Troubleshooting and interview prep
Check target health reason codes, listener rules, route tables, security groups, NACLs, application bind address, health path and bootstrap logs. Be ready to explain ALB vs NLB, listener vs target group, health checks, target tracking vs step scaling, cooldown/warmup, lifecycle hooks and graceful connection draining.

## Exercises
Deploy a stateless web tier across two AZs, simulate an unhealthy instance, generate safe test load and diagnose a deliberately broken health-check path.
