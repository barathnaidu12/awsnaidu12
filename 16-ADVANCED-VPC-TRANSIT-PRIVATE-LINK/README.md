# Advanced VPC Networking — Transit Gateway, PrivateLink, VPN and Direct Connect

## 1. Learning objectives
Design multi-VPC networks, route traffic through Transit Gateway (TGW), expose services privately with PrivateLink, connect on-premises networks and troubleshoot hybrid routing. Prerequisites: CIDR/subnetting, route tables, security groups, DNS and IP routing.

## 2. Address planning and segmentation
Plan non-overlapping CIDRs across VPCs, data centres, VPNs and future Regions. Reserve ranges for growth. A workload VPC commonly separates public ingress, private application and isolated data subnets across multiple AZs. Public/private is determined by routes, not subnet names.

## 3. Transit Gateway architecture
TGW is a regional network hub connecting VPCs, Site-to-Site VPNs, Direct Connect gateways and supported attachments.
    VPC-A ─┐
    VPC-B ─┼── Transit Gateway ── VPN / Direct Connect
    VPC-C ─┘
Each attachment is associated with a TGW route table. Routes can be propagated or added statically. Association determines the route table used by traffic arriving from an attachment; propagation installs routes learned from an attachment into selected tables. Separate tables can isolate production, development and inspection networks.

## 4. TGW deployment sequence
1. Allocate non-overlapping CIDRs.
2. Create TGW and select DNS/ASN settings.
3. Create VPC attachments using subnets in multiple AZs.
4. Associate each attachment with the intended route table.
5. Enable only required route propagation or add static routes.
6. Add VPC route-table routes pointing to TGW.
7. Verify return routes, security groups, NACLs and host firewalls.
8. Test allowed and intentionally denied paths.
9. Review attachment, processing and inter-Region charges.

CLI:
    aws ec2 describe-transit-gateways
    aws ec2 describe-transit-gateway-attachments
    aws ec2 describe-transit-gateway-route-tables
    aws ec2 search-transit-gateway-routes --transit-gateway-route-table-id TGW_RT_ID --filters Name=state,Values=active

## 5. Peering vs TGW
VPC peering is one-to-one and does not support transitive routing. TGW centralizes many networks and segmentation but adds attachment, data processing and route-management costs. Choose based on topology, scale and operations.

## 6. PrivateLink and endpoints
PrivateLink exposes a specific service privately through endpoint network interfaces without public IP connectivity. A provider publishes an endpoint service backed by supported load-balancer infrastructure and controls allowed principals. A consumer creates an interface endpoint and may require provider acceptance.
Gateway endpoints use route tables for supported services such as S3 and DynamoDB. Interface endpoints create ENIs in selected subnets and use security groups. Endpoint policies add an authorization layer; they do not replace IAM or resource policies.

## 7. PrivateLink lab
Provider: create a test service behind a supported Network Load Balancer, configure endpoint service and allowed principals. Consumer: create an interface endpoint in private subnets, select subnets/AZs, configure endpoint security groups and enable private DNS only after checking DNS prerequisites. Validate connection state and test from a private host. Remove endpoints and provider resources after testing.

## 8. Hybrid connectivity and DNS
Site-to-Site VPN uses IPsec tunnels over the internet and commonly BGP for dynamic routing. Direct Connect provides dedicated connectivity through a Direct Connect location/provider; encryption is not inherent to every configuration. Add VPN over Direct Connect or application encryption when confidentiality is required. A Direct Connect gateway supports selected TGW/VGW architectures.
For hybrid DNS, understand Route 53 Resolver inbound/outbound endpoints, forwarding rules and private hosted zones. Correct IP routing does not guarantee name resolution.

## 9. Terraform pattern
    resource "aws_ec2_transit_gateway" "hub" {
      description                     = "Shared network hub"
      default_route_table_association = "disable"
      default_route_table_propagation = "disable"
      dns_support                     = "enable"
    }
    resource "aws_ec2_transit_gateway_vpc_attachment" "app" {
      transit_gateway_id = aws_ec2_transit_gateway.hub.id
      vpc_id             = var.app_vpc_id
      subnet_ids         = var.tgw_attachment_subnet_ids
    }
Production code must explicitly manage TGW route tables, associations, propagations, VPC routes and dependencies. Avoid broad default propagation without a segmentation decision.

## 10. Security and observability
Use least-privilege security groups, NACLs where stateless subnet controls are required, endpoint policies, private DNS, TLS, centralized inspection and VPC Flow Logs. Use Reachability Analyzer and TGW/VPN metrics.
Troubleshooting: inspect CIDR overlap; attachment state; route-table association/propagation; blackhole routes; VPC return routes; asymmetric firewall paths; endpoint principal acceptance; endpoint DNS/private hosted zone conflicts; VPN IKE/IPsec/BGP; Direct Connect VLAN/ASN/peer IP; MTU/path-MTU issues.

## 11. Cost and performance
TGW may charge attachment-hours, data processing and inter-Region transfer. Interface endpoints charge endpoint-hours and data processed. VPN, Direct Connect and transfer costs differ. Measure latency/throughput, avoid unnecessary cross-AZ/Region paths and plan endpoint placement.

## 12. Interview Q&A
Does peering support transitive routing? No. What is TGW association? It selects the route table used by traffic arriving from an attachment. What is propagation? It installs learned routes into a TGW route table. PrivateLink vs peering? Service exposure vs network connectivity. Gateway vs interface endpoint? Route-table target vs ENI with security group. VPN vs Direct Connect? IPsec over internet vs dedicated connectivity requiring separate encryption design.

## 13. Exercises and production checklist
Build two VPCs connected by TGW with isolated route tables; document packet path; configure S3 gateway endpoint; create PrivateLink provider/consumer lab; draw hybrid DNS/VPN architecture.
Checklist: CIDR plan; route ownership; segmentation; AZ coverage; return path; endpoint policy; DNS plan; flow logs; encryption; cost estimate; failover test; teardown plan.

Official docs: [Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/), [PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/), [VPN](https://docs.aws.amazon.com/vpn/latest/s2svpn/), [Direct Connect](https://docs.aws.amazon.com/directconnect/latest/UserGuide/).