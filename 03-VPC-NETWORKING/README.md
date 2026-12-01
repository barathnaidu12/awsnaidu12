# Amazon VPC and Networking

## Definition

A Virtual Private Cloud (VPC) is a logically isolated virtual network in an AWS Region. You select an IPv4/IPv6 address range and create subnets, routing and security controls.

## Core components

- CIDR: IP address range, for example 10.20.0.0/16.
- Subnet: a range in one AZ; public/private behaviour is determined by routing and addressing.
- Route table: destination-to-next-hop rules.
- Internet Gateway (IGW): internet routing for appropriately addressed resources.
- NAT Gateway: allows private IPv4 workloads to initiate outbound connections; it does not permit unsolicited inbound connections.
- Security Group: stateful virtual firewall on network interfaces.
- Network ACL: stateless subnet-level filter.
- VPC endpoint: private connectivity to supported AWS services.

## Typical two-tier architecture

```text
Internet
   |
Internet Gateway
   |
Public subnet: Application Load Balancer
   |
Private application subnets (multiple AZs)
   |
Private database subnets
```

Private application instances can use a NAT Gateway for required outbound IPv4 access or VPC endpoints for supported AWS services.

## Console lab

1. Open VPC → Your VPCs → Create VPC.
2. Choose a non-overlapping CIDR such as 10.20.0.0/16.
3. Create public and private subnets in at least two AZs.
4. Create and attach an Internet Gateway.
5. Add a default route to the IGW only in the public route table.
6. For private outbound IPv4, create a NAT Gateway in a public subnet and route private subnet traffic to it.
7. Configure security groups with only required source/destination ports.
8. Validate routes, subnet associations and connectivity.

NAT Gateways and other network resources can incur charges. Check current pricing and clean up after the lab.

## CLI inspection

```bash
aws ec2 describe-vpcs
aws ec2 describe-subnets
aws ec2 describe-route-tables
aws ec2 describe-security-groups
```

## Troubleshooting checklist

Check DNS settings, route-table association, longest-prefix route match, IGW attachment, public IP assignment, NAT state and routes, security-group rules, NACL rules, OS firewall and application listener.

## Interview questions

- Public subnet vs private subnet?
- Security Group vs NACL?
- IGW vs NAT Gateway?
- Why deploy across multiple AZs?
- What is a VPC endpoint?

## Official references

- https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html
- https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Security.html
