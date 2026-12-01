# Elastic Load Balancing (ELB) and EC2 Auto Scaling

## 1. Learning objectives

Understand why load balancing and horizontal scaling are separate concerns; compare ALB, NLB and Gateway Load Balancer; configure listeners, rules, target groups and health checks; build an Auto Scaling group; and troubleshoot unhealthy targets and scaling events.

Prerequisites: VPC subnets across Availability Zones, EC2, security groups and basic HTTP.

## 2. What are these services?

Elastic Load Balancing distributes client traffic across registered targets. EC2 Auto Scaling maintains a desired number of EC2 instances and can scale capacity in response to policies or schedules. A load balancer routes traffic; an Auto Scaling group manages fleet capacity. They are commonly integrated but are distinct services.

## 3. Analogy and limitations

A load balancer is like a reception desk directing visitors to available service counters. Auto Scaling opens or closes counters as demand changes. The analogy does not capture connection state, routing algorithms, health-check thresholds or capacity warm-up.

## 4. Why use them?

They improve availability, distribute traffic, support rolling deployments and adapt capacity to demand. They do not automatically make an application highly available if all instances share one AZ, depend on one database, or fail the same way. Scaling cannot fix inefficient code or an overloaded downstream dependency by itself.

## 5. Load balancer types

- **Application Load Balancer (ALB):** Layer 7 HTTP/HTTPS; host/path/header/query routing, redirects, fixed responses, WebSockets and HTTP/2 support. Common for web apps and microservices.
- **Network Load Balancer (NLB):** Layer 4 TCP/UDP/TLS; high-performance low-latency network traffic and static IP use cases. Source IP preservation and target behaviour depend on configuration.
- **Gateway Load Balancer (GWLB):** distributes traffic to virtual appliances such as firewalls using GENEVE encapsulation.
- **Classic Load Balancer:** legacy generation; generally prefer ALB/NLB for new designs unless a specific compatibility need exists.

## 6. Core concepts

- Listener: protocol and port accepting connections.
- Rule: ALB conditions and actions, evaluated by priority with a default action.
- Target group: registered EC2 instances, IP addresses, Lambda functions or other supported targets depending on LB type.
- Health check: periodic request/connection used to judge target health.
- Cross-zone load balancing: distributes traffic across enabled AZs according to LB-type/configuration behaviour.
- Deregistration delay: time allowed for in-flight requests to complete during target removal.
- Stickiness: routes a client consistently to a target for a configured period; do not use as a substitute for shared session storage.
- Launch template: versioned EC2 launch configuration for an Auto Scaling group.
- Desired/min/max capacity: target fleet size and allowed boundaries.
- Scaling policy: target tracking, step scaling or scheduled scaling.
- Instance refresh: controlled replacement of instances after launch template changes.
- Lifecycle hook: pauses instance launch/termination workflow for custom actions.
- Warm-up/cooldown: avoids reacting too quickly while new capacity is not yet ready.

## 7. Architecture and request flow

    Internet
       │
    ALB listener :443 (TLS certificate)
       │ host/path rule
       ▼
    Target group ── health checks ──► EC2-A (AZ-a)
                 └─────────────────► EC2-B (AZ-b)
                                         ▲
    Auto Scaling group: min / desired / max
       ├─ launch template + instance profile
       ├─ health replacement
       └─ target tracking policy

The ALB security group should accept client traffic; EC2 security groups should accept application traffic only from the ALB security group. Put instances in private subnets where possible.

## 8. Scaling policy choices

- Target tracking: maintain a metric near a target, such as average CPU or ALB requests per target.
- Step scaling: add/remove capacity based on alarm breach magnitude.
- Simple scaling: older cooldown-oriented policy; target tracking/step scaling are often preferred.
- Scheduled scaling: predictable time-based demand.
- Predictive scaling: forecasts recurring patterns when suitable history is available.
- Manual scaling: set desired capacity for controlled operations.

Scale on a metric that reflects workload demand. CPU is not always the best signal for queue-driven or I/O-bound applications.

## 9. Integrations

ELB/Auto Scaling integrate with EC2, VPC, ACM certificates, Route 53, WAF (ALB), CloudWatch, CloudTrail, Systems Manager, IAM, AWS Config, CodeDeploy and ECS/EKS target registration patterns.

## 10. Console walkthrough

1. Create or select a VPC with at least two public subnets for an internet-facing ALB and private subnets for application instances.
2. Create an ALB security group allowing HTTPS from intended clients.
3. Create an EC2 security group allowing the application port only from the ALB security group.
4. Create a target group with the correct protocol, port, health-check path and success matcher.
5. Create an ALB and HTTPS listener; select an ACM certificate in the same Region.
6. Create a launch template with an approved AMI, instance profile, security group and bootstrap configuration.
7. Create an Auto Scaling group across at least two AZs and attach the target group.
8. Set min/desired/max capacity and add a target-tracking policy.
9. Wait for targets to become healthy; test the application through the ALB DNS name.
10. Terminate one test instance and observe replacement. Delete lab resources in dependency order when done.

## 11. CLI operations

    aws elbv2 describe-load-balancers --region ap-south-1
    aws elbv2 describe-target-groups --region ap-south-1
    aws elbv2 describe-target-health --target-group-arn TARGET_GROUP_ARN --region ap-south-1
    aws autoscaling describe-auto-scaling-groups --region ap-south-1
    aws autoscaling set-desired-capacity --auto-scaling-group-name LAB_ASG --desired-capacity 2 --honor-cooldown --region ap-south-1
    aws autoscaling describe-scaling-activities --auto-scaling-group-name LAB_ASG --region ap-south-1

Inspect target health and scaling activities after every test. Do not change production desired capacity without an approved change.

## 12. Application readiness

Expose a lightweight health endpoint that confirms the process can serve traffic. Decide whether it should check only local readiness or critical dependencies; overly deep health checks can remove every target during a shared database outage. Handle SIGTERM gracefully, stop accepting new work and finish in-flight requests within the deregistration window.

## 13. Terraform example

    resource "aws_lb_target_group" "web" {
      name     = "web-lab"
      port     = 80
      protocol = "HTTP"
      vpc_id   = var.vpc_id
      health_check {
        path                = "/health"
        matcher             = "200-399"
        healthy_threshold   = 2
        unhealthy_threshold = 3
        interval            = 30
      }
    }

    resource "aws_lb" "web" {
      name               = "web-lab"
      load_balancer_type = "application"
      subnets            = var.public_subnet_ids
      security_groups    = [var.alb_security_group_id]
    }

    resource "aws_lb_listener" "http" {
      load_balancer_arn = aws_lb.web.arn
      port              = 80
      protocol          = "HTTP"
      default_action {
        type             = "forward"
        target_group_arn = aws_lb_target_group.web.arn
      }
    }

For production, redirect HTTP to HTTPS, configure ACM, access logs, WAF where appropriate, private target subnets, launch template, Auto Scaling group and scaling policies. Validate provider schema and plan before apply.

## 14. End-to-end project: resilient two-AZ web application

Deploy a stateless web service on EC2 across two private subnets. Put an internet-facing ALB in public subnets, terminate TLS with ACM, restrict instance ingress to the ALB security group, and attach an Auto Scaling group. Add target tracking based on requests per target or a workload-appropriate metric. Publish application logs and alarms to CloudWatch. Test instance loss, failed health checks, scale-out and rolling instance refresh.

## 15. Security

- Terminate TLS using a current ACM certificate and secure listener policy.
- Restrict target ingress to the load balancer security group.
- Use private target subnets and least-privilege instance roles.
- Enable access logs and CloudTrail control-plane auditing.
- Use AWS WAF with ALB where application-layer protection is needed.
- Protect launch templates and AMIs; patch and scan instances.
- Avoid exposing management ports to the internet.
- Ensure health endpoints do not disclose secrets or internal topology.

## 16. Monitoring and operations

Monitor ALB RequestCount, TargetResponseTime, HTTPCode_ELB_5XX_Count, HTTPCode_Target_5XX_Count, HealthyHostCount, UnHealthyHostCount, rejected connections and consumed capacity units as applicable. For Auto Scaling monitor GroupDesiredCapacity, GroupInServiceInstances, pending instances, scaling activities and EC2 status. Alarm on sustained unhealthy targets and insufficient healthy capacity.

## 17. Troubleshooting

1. **Targets unhealthy:** check health path/port, success matcher, app bind address, instance security group, NACL and application logs.
2. **ALB returns 503:** no healthy registered targets, listener default action/rules or target registration issue.
3. **ALB returns 502/504:** application protocol mismatch, connection reset, slow backend or timeout; inspect target logs and latency.
4. **Cannot connect to ALB:** verify listener, ALB security group, subnet routes, DNS and internet-facing/internal scheme.
5. **Instances fail to launch:** inspect Auto Scaling activities, quotas, subnet IP capacity, AMI, instance type capacity and IAM permissions.
6. **Scaling does not occur:** inspect policy attachment, CloudWatch alarm state, metric dimensions, cooldown/warm-up and min/max limits.
7. **Scale oscillation:** tune target, warm-up, evaluation periods and policy; use a stable workload metric.
8. **Deployment causes outage:** use rolling/blue-green strategy, sufficient healthy capacity, lifecycle hooks and rollback.

## 18. Availability and recovery

Use multiple AZs, capacity headroom and health-based replacement. For deployments, use instance refresh with minimum healthy percentage and checkpoints or CodeDeploy strategies. Store sessions outside instances and keep application nodes stateless. Test AZ impairment assumptions and database dependencies; two-AZ compute does not guarantee end-to-end resilience.

## 19. Cost and performance

Load balancers incur hourly and capacity/usage-related charges; data transfer and public IPv4 may add cost. Auto Scaling does not make instances free—it changes fleet size. Right-size instances, tune target capacity, avoid excessive health checks, use keep-alive appropriately, and remove unused load balancers/target groups. Check current pricing for each LB type and Region.

## 20. Interview questions and answers

**Q1. ALB vs NLB?** ALB routes HTTP-aware Layer 7 requests; NLB handles Layer 4 TCP/UDP/TLS traffic.

**Q2. Listener vs target group?** Listener accepts connections and applies rules; target group defines destinations and health checks.

**Q3. What happens when a target is unhealthy?** The load balancer stops routing new requests to it while it is considered unhealthy; Auto Scaling health integration can replace instances when configured.

**Q4. What is target tracking?** A policy that adjusts desired capacity to keep a selected metric near a target value.

**Q5. Why use multiple AZs?** To tolerate AZ-level failures and distribute capacity.

**Q6. Does ALB replace Auto Scaling?** No. ALB routes traffic; Auto Scaling manages compute fleet capacity.

**Q7. What is deregistration delay?** A draining period allowing in-flight requests to complete before a target is removed.

**Q8. Why might scaling lag?** Metric collection/evaluation, launch time, bootstrap, health checks and warm-up all add delay.

## 21. Hands-on exercises

- Create an ALB with HTTP listener and target group.
- Register two test targets and deliberately fail one health endpoint.
- Attach an Auto Scaling group across two AZs.
- Configure target tracking and generate controlled test load.
- Perform an instance refresh after changing the launch template.
- Inspect ALB access logs and CloudWatch metrics.

## 22. Production checklist and glossary

Checklist: multi-AZ; TLS; least-privilege security groups; private targets; health endpoint; alarms; access logs; scaling limits; capacity headroom; graceful shutdown; deployment rollback; cost review.

Glossary: ALB = Application Load Balancer; NLB = Network Load Balancer; GWLB = Gateway Load Balancer; ASG = Auto Scaling group; AZ = Availability Zone; ACM = Certificate Manager.

Official references: [ELB User Guide](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/), [Auto Scaling User Guide](https://docs.aws.amazon.com/autoscaling/ec2/userguide/), [ELB pricing](https://aws.amazon.com/elasticloadbalancing/pricing/), [Auto Scaling](https://aws.amazon.com/ec2/autoscaling/).
