# Advanced VPC, Transit Gateway and PrivateLink

## VPC design foundations
Plan non-overlapping CIDR ranges before deployment. Use multiple AZs, separate public, private application and isolated data subnets, and explicit route tables. Avoid assuming subnet names determine routing behavior.

## Transit Gateway
Transit Gateway is a regional network hub that connects VPCs and on-premises networks through attachments. Route tables control propagation and association, enabling segmentation between environments. It simplifies large hub-and-spoke topologies compared with many individual peerings.

### Design checklist
- Allocate non-overlapping CIDRs.
- Define attachment and route-table segmentation.
- Decide which routes propagate and which are static.
- Consider inspection VPC/firewall insertion for centralized egress.
- Plan inter-Region connectivity separately.
- Review data processing, attachment and inter-Region transfer costs.

CLI:
```bash
aws ec2 describe-transit-gateways
aws ec2 describe-transit-gateway-attachments
aws ec2 describe-transit-gateway-route-tables
aws ec2 search-transit-gateway-routes --transit-gateway-route-table-id "$TGW_RT_ID" --filters Name=state,Values=active
```

## PrivateLink and VPC endpoints
PrivateLink exposes a service privately through interface endpoints and endpoint services without requiring public IP connectivity. Gateway endpoints provide private routing to supported services such as S3 and DynamoDB. Interface endpoints create endpoint network interfaces in selected subnets and use security groups.

### Implementation lab
1. Create two test VPCs with non-overlapping address ranges.
2. Attach both to a Transit Gateway.
3. Create separate TGW route tables for environments and associate/propagate routes intentionally.
4. Verify allowed and denied connectivity using test instances.
5. Create an interface endpoint for a supported AWS service and restrict its endpoint security group.
6. Test DNS and connectivity from private subnets.
7. Remove attachments/endpoints and lab resources after testing.

## VPN and Direct Connect
Site-to-Site VPN provides encrypted IPsec connectivity over the internet. Direct Connect provides dedicated network connectivity from an on-premises location to AWS; encryption is not inherent to every Direct Connect configuration, so design additional encryption where required. BGP is commonly used for dynamic route exchange.

## Troubleshooting
Check CIDR overlap, attachment state, route table association/propagation, blackhole routes, security groups, NACLs, DNS, endpoint policies, private DNS conflicts, VPN tunnel/BGP status and on-premises return routes. Use Reachability Analyzer and VPC Flow Logs to narrow the fault domain.

## Security and interview questions
Explain peering vs Transit Gateway, gateway vs interface endpoint, PrivateLink vs VPC peering, VPN vs Direct Connect, route propagation, asymmetric routing and centralized inspection. Build a segmented hub-and-spoke lab and document the route path for each test.
