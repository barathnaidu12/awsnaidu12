# Amazon VPC and Networking — Detailed Learning Chapter

## Section 1: What is a VPC?

A Virtual Private Cloud (VPC) is a logically isolated network in an AWS Region. You choose address ranges and configure subnets, route tables, gateways and network controls. Each subnet belongs to one Availability Zone.

**Analogy:** a VPC is a private campus. Subnets are separate areas, route tables are road signs, security groups are access rules on individual buildings and network ACLs are subnet checkpoints. This analogy is conceptual; AWS networking is implemented using distributed infrastructure.

## Section 2: CIDR and subnet planning

Example VPC: 10.20.0.0/16.

| Subnet | AZ | Example CIDR | Purpose |
|---|---|---|---|
| Public A | AZ-a | 10.20.1.0/24 | Internet-facing load balancer |
| Public B | AZ-b | 10.20.2.0/24 | Internet-facing load balancer |
| App A | AZ-a | 10.20.11.0/24 | Private application tier |
| App B | AZ-b | 10.20.12.0/24 | Private application tier |
| Data A | AZ-a | 10.20.21.0/24 | Database subnet group |
| Data B | AZ-b | 10.20.22.0/24 | Database subnet group |

Plan non-overlapping CIDRs across VPCs and on-premises networks before deployment. AWS reserves addresses in each IPv4 subnet.

## Section 3: Core components

- VPC: regional network boundary.
- Subnet: address range in one AZ.
- Route table: destination prefix to next-hop mapping.
- Internet Gateway: VPC attachment for internet routing.
- NAT Gateway: managed outbound IPv4 translation for private subnet clients.
- Security Group: stateful allow rules attached to network interfaces/resources.
- Network ACL: stateless subnet-level inbound and outbound rules.
- VPC endpoint: private connectivity to supported AWS services or endpoint services.
- VPC peering: private point-to-point VPC connectivity; non-transitive.
- Transit Gateway: regional network hub for many VPC and network attachments.
- VPC Flow Logs: network flow metadata, not packet capture.

## Section 4: Public vs private subnet

A subnet is commonly considered public when its associated route table sends internet-bound traffic to an Internet Gateway. A private subnet has no direct Internet Gateway route. A private IPv4 subnet may use a NAT Gateway for outbound internet access.

A public IP alone does not make an instance reachable. Route tables, IGW attachment, security groups, NACLs and host firewall must all permit the path.

## Section 5: Understand packet flow

### Internet client to public ALB

Client → Internet → IGW → public subnet route → ALB network interface → ALB security group → target security group → application target.

### Private instance to internet for updates

Private instance → private route table → NAT Gateway in public subnet → public route table → IGW → internet. Check NAT health, routes, DNS and egress rules.

### Private instance to S3

Instance → route table S3 prefix-list route → S3 gateway endpoint → endpoint policy and bucket/IAM policies → S3. This can avoid NAT for S3 traffic.

## Section 6: Console lab — segmented VPC

1. Open VPC → Your VPCs → Create VPC with IPv4 CIDR 10.20.0.0/16.
2. Create two public and two private application subnets in separate AZs.
3. Create and attach an Internet Gateway.
4. Create a public route table with local route and 0.0.0.0/0 to the IGW; associate only public subnets.
5. Create a NAT Gateway in a public subnet and allocate an Elastic IP. NAT incurs charges.
6. Create private route tables with default route to NAT; associate private application subnets.
7. Create an application security group that allows the application port only from the ALB security group.
8. Launch a disposable private test instance with Systems Manager access.
9. Test DNS and outbound connectivity; inspect Flow Logs if traffic fails.
10. Delete instances, NAT Gateways, Elastic IP allocations and other billable resources after the lab.

## Section 7: CLI inspection commands

    aws ec2 describe-vpcs
    aws ec2 describe-subnets --filters Name=vpc-id,Values="$VPC_ID"
    aws ec2 describe-route-tables --filters Name=vpc-id,Values="$VPC_ID"
    aws ec2 describe-internet-gateways
    aws ec2 describe-nat-gateways --filter Name=vpc-id,Values="$VPC_ID"
    aws ec2 describe-security-groups --filters Name=vpc-id,Values="$VPC_ID"
    aws ec2 describe-network-acls --filters Name=vpc-id,Values="$VPC_ID"
    aws ec2 describe-vpc-endpoints --filters Name=vpc-id,Values="$VPC_ID"

Use Reachability Analyzer and VPC Flow Logs to diagnose supported network paths. The commands require appropriate IAM permissions.

## Section 8: Terraform starter

    resource "aws_vpc" "lab" {
      cidr_block           = "10.20.0.0/16"
      enable_dns_support   = true
      enable_dns_hostnames = true
      tags = { Name = "cloud-devops-lab" }
    }

    resource "aws_internet_gateway" "igw" {
      vpc_id = aws_vpc.lab.id
    }

    resource "aws_subnet" "public_a" {
      vpc_id                  = aws_vpc.lab.id
      cidr_block              = "10.20.1.0/24"
      availability_zone       = "ap-south-1a"
      map_public_ip_on_launch = true
    }

    resource "aws_route_table" "public" {
      vpc_id = aws_vpc.lab.id
      route {
        cidr_block = "0.0.0.0/0"
        gateway_id = aws_internet_gateway.igw.id
      }
    }

    resource "aws_route_table_association" "public_a" {
      subnet_id      = aws_subnet.public_a.id
      route_table_id = aws_route_table.public.id
    }

This is a teaching fragment, not a complete production VPC. Add private subnets, NAT/endpoints, flow logs, security groups, multiple AZs, tags, outputs and cost controls. Prefer AZ data sources/variables in reusable modules.

## Section 9: Network security

- Place application and database tiers in private subnets unless public access is required.
- Use security-group references between tiers rather than broad CIDRs.
- Remember security groups are stateful and NACLs are stateless.
- Restrict egress based on application requirements.
- Use VPC endpoints for supported AWS service traffic where appropriate.
- Enable Flow Logs and protect log destinations.
- Consider centralized inspection for complex environments.
- Plan IPv6 separately; IPv4 NAT assumptions do not automatically apply.
- Do not expose SSH/RDP to the entire internet.

## Section 10: Troubleshooting network connectivity

1. Confirm source/destination IP, port, protocol and DNS result.
2. Confirm subnet, AZ and route table association.
3. Check the most-specific route and next-hop state.
4. Check security-group ingress/egress.
5. Check NACL inbound and outbound rules, including return ports.
6. Check IGW, NAT, TGW, VPN or endpoint attachment and routes.
7. Check host firewall, service bind address and listening port.
8. Check return route and asymmetric routing.
9. Use Flow Logs and Reachability Analyzer to narrow the fault.

Linux commands: ip route, ip addr, ss -lntup, curl -v, dig and traceroute where permitted.

## Section 11: Interview questions and answers

**Public vs private subnet?** Explain the route table and Internet Gateway/NAT targets; subnet names do not determine behavior.

**IGW vs NAT Gateway?** IGW provides internet routing for appropriately addressed resources; NAT Gateway supports outbound IPv4 connections from private subnets.

**Security Group vs NACL?** Security groups are stateful resource-level controls; NACLs are stateless subnet-level controls.

**VPC peering vs Transit Gateway?** Peering is point-to-point and non-transitive; Transit Gateway is a hub for many attachments and segmented route tables.

**Gateway vs interface endpoint?** Gateway endpoints use route-table prefix-list routes for supported services; interface endpoints use endpoint network interfaces and PrivateLink.

**Why can ping fail while an application works?** ICMP may be blocked even though the application's TCP port is allowed.

## Section 12: Hands-on challenges

- Build the two-AZ public/private network.
- Prove public clients can reach only the load balancer, not private instances.
- Prove a private instance can reach S3 using a gateway endpoint.
- Break a route and diagnose the failure.
- Enable Flow Logs and document the traffic path.
- Calculate the lab's likely NAT Gateway cost before creating it and delete all resources afterward.

## Official references

- https://docs.aws.amazon.com/vpc/latest/userguide/
- https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html
- https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html
- https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html
