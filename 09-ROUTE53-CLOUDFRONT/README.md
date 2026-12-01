# Amazon Route 53 and CloudFront — DNS, TLS and Global Content Delivery

## 1. Learning objectives
Explain DNS resolution, create public/private hosted zones, select routing policies, configure health checks, distribute content through CloudFront, secure private S3 origins with Origin Access Control (OAC), configure HTTPS and troubleshoot DNS/CDN errors. Prerequisites: DNS records, HTTP/HTTPS, TLS, S3, VPC and load balancers.

## 2. DNS foundations
DNS maps names to records. A resolver asks authoritative name servers for an answer and caches it according to TTL. Common records:
- A: IPv4 address.
- AAAA: IPv6 address.
- CNAME: alias from one DNS name to another; generally not used at the zone apex.
- MX: mail exchanger.
- TXT: text values often used for domain verification and email security.
- NS/SOA: delegation and zone authority metadata.
- Alias: Route 53-specific capability that can point supported names to AWS resources and work at the zone apex.
A DNS change may not appear immediately because resolvers cache answers. Lowering TTL before a planned migration can help, but cached records may persist until previous TTL expiry.

## 3. Route 53 concepts
A hosted zone contains DNS records for a domain. A public hosted zone answers public DNS queries; a private hosted zone answers within associated VPCs. Domain registration and DNS hosting are related but separate. When using a public hosted zone, registrar name-server delegation must point to the hosted zone's authoritative NS records. Private hosted zones require VPC association and correct resolver configuration.

## 4. Routing policies
- **Simple:** straightforward record response.
- **Weighted:** distribute DNS responses by configured weights, useful for gradual traffic shifting.
- **Latency:** return records associated with lower measured latency Regions.
- **Failover:** primary/secondary answers based on health evaluation.
- **Geolocation:** route based on query origin geography.
- **Geoproximity:** route based on geographic distance with optional bias.
- **Multivalue answer:** return multiple healthy records.
DNS routing is not equivalent to per-request load balancing. TTL and resolver caching affect how quickly clients observe changes. Health checks do not guarantee application correctness; test a meaningful endpoint and understand health-check vantage points.

## 5. Route 53 console lab
1. Use a domain you own or a sandbox subdomain.
2. Create a public hosted zone and record its NS/SOA values.
3. Confirm registrar delegation before expecting public resolution.
4. Create an A/AAAA alias to a supported AWS target or a record to a test endpoint.
5. Validate with dig and multiple public resolvers.
6. Optionally create a health check and failover record set in a test domain.
7. For private DNS, create a private hosted zone and associate only intended VPCs.
Do not change production name servers without recording current records and preparing a rollback plan.

CLI:
    aws route53 list-hosted-zones
    aws route53 list-resource-record-sets --hosted-zone-id ZONE_ID
    dig example.com A
    dig example.com NS
    dig @1.1.1.1 example.com A

## 6. CloudFront architecture
CloudFront is a content delivery network (CDN) that caches and serves content from edge locations. An origin may be a private S3 bucket, ALB or custom HTTP server. A distribution defines origins, cache behaviours, viewer protocol policy, allowed methods, TLS, logging and geographic restrictions. Cache behaviours route path patterns to origins and policies.

## 7. Cache policy and request behaviour
A cache key determines which request properties create distinct cached objects. Include only required query strings, cookies and headers; too many values reduce cache hit ratio. Origin request policies control what is forwarded to the origin. For personalised or authenticated content, avoid shared caching unless the cache key and response controls are designed correctly. Use versioned asset names for static content to reduce invalidations.

## 8. Secure private S3 origin with OAC
Prefer Origin Access Control (OAC) for supported S3 origins. Configure the CloudFront distribution to sign origin requests and add a bucket policy allowing only the intended distribution. Keep S3 Block Public Access enabled. Do not make the bucket public simply to fix a CloudFront 403. Review bucket policy, distribution ID, signing behaviour, KMS permissions and object ownership.

## 9. HTTPS and custom domain
For a standard CloudFront viewer certificate, use an ACM certificate in US East (N. Virginia) for the distribution. Validate domain ownership, cover the exact alternate domain names, attach the certificate, and create a Route 53 alias to the distribution. Enforce HTTPS at the viewer. For an ALB origin, configure TLS between CloudFront and origin as well; viewer HTTPS alone does not secure every hop.

## 10. Console lab: static website delivery
1. Create a private S3 bucket with public access blocked and upload static assets.
2. Create a CloudFront distribution with the bucket as origin.
3. Configure OAC and update the bucket policy for the distribution.
4. Configure default root object, cache behaviour and HTTPS viewer policy.
5. Wait for distribution deployment and test the CloudFront domain.
6. Verify direct S3 object access is denied while CloudFront succeeds.
7. If using a custom domain, create/validate the ACM certificate in the required Region and add Route 53 alias records.
8. Change a versioned asset and test cache behaviour/invalidation.
9. Delete the distribution only after disabling it and understanding deployment wait time; then clean related resources.

## 11. CLI operations
    aws cloudfront list-distributions
    aws cloudfront get-distribution --id DISTRIBUTION_ID
    aws cloudfront create-invalidation --distribution-id DISTRIBUTION_ID --paths "/index.html"
    aws route53 list-resource-record-sets --hosted-zone-id ZONE_ID
CloudFront configuration changes deploy asynchronously. Check distribution status before assuming a change is live.

## 12. Terraform patterns
    resource "aws_route53_zone" "public" {
      name = var.domain_name
    }

    resource "aws_cloudfront_origin_access_control" "site" {
      name                              = "site-oac"
      origin_access_control_origin_type = "s3"
      signing_behavior                  = "always"
      signing_protocol                  = "sigv4"
    }
A complete configuration also needs S3 bucket, public access block, bucket policy scoped to the distribution, origin, cache policy, distribution, ACM certificate, DNS alias, logging and tags. Use provider documentation for current arguments and review the plan carefully.

## 13. Security and performance
Use HTTPS, OAC, least-privilege origin access, restrictive cache keys, secure TLS policies and WAF where appropriate. Consider signed URLs/cookies for private content. Monitor cache hit ratio, origin latency, 4xx/5xx, bytes and request count. Configure origin timeouts and failover only when the application can safely serve alternate origins. Avoid caching private user data or authorization responses publicly.

## 14. Troubleshooting
- **NXDOMAIN:** check hosted zone, registrar delegation, record name and whether the correct zone is authoritative.
- **Wrong DNS answer:** inspect record type, alias target, TTL and resolver cache.
- **Failover delayed:** account for health-check evaluation, DNS TTL and resolver caching.
- **CloudFront 403:** inspect OAC/bucket policy, object key, KMS decrypt permissions, WAF, signed URL/cookie and origin access.
- **CloudFront 502/504:** check origin DNS, TLS certificate/hostname, security groups, origin response and timeout.
- **Certificate mismatch:** verify SAN coverage, ACM Region, validation status and alternate domain names.
- **Stale content:** inspect cache policy/TTL, object version and invalidation path.
- **Dynamic response cached incorrectly:** review cache key, origin request policy, cookies/headers and cache-control headers.
- **Private hosted zone not resolving:** check VPC association, DNS support/hostnames, resolver rules and split-horizon overlap.
- **CloudFront cannot reach ALB:** check ALB scheme, listener, origin protocol, security groups and origin DNS.

## 15. Availability, cost and operations
Route 53 costs depend on hosted zones, queries, health checks and domain registration. CloudFront costs depend on requests, data transfer, features, invalidations and origin traffic. Check current Region/price class and pricing. Use logs/metrics, alarms and cost budgets. Test DNS failover and origin recovery before production. DNS health-based routing does not replace application-level resilience.

## 16. Interview questions and answers
**Q1. Alias vs CNAME?** Alias is a Route 53 feature for supported AWS targets and zone-apex use; CNAME maps a name to another DNS name and has apex restrictions.

**Q2. Public vs private hosted zone?** Public zones resolve on public DNS; private zones resolve within associated VPC resolver contexts.

**Q3. What does TTL do?** It controls how long resolvers may cache a DNS answer.

**Q4. Weighted vs latency routing?** Weighted controls response proportions; latency routing selects based on measured network latency.

**Q5. What is a CDN?** A distributed edge network that caches content closer to viewers to reduce latency and origin load.

**Q6. Cache policy vs origin request policy?** Cache policy defines cache-key inputs and TTL; origin request policy controls additional values forwarded to the origin.

**Q7. OAC vs public bucket?** OAC allows CloudFront to access a private S3 origin using signed origin requests; public access is not needed.

**Q8. Why must CloudFront ACM certificate be in us-east-1?** CloudFront's viewer certificate integration requires the certificate in the designated Region.

## 17. Hands-on exercises and production checklist
Exercises: create hosted zone and verify delegation; build private S3 origin with OAC; attach HTTPS custom domain; test cache hit/miss; configure weighted DNS; practise failover; inspect 403 and 502 failures.

Checklist: authoritative DNS verified; low-risk migration/rollback; private origin; OAC; HTTPS viewer and origin; minimal cache key; no private-data caching; logs/metrics; alarms; cost review; tested failover.

## 18. Glossary and official references
- CDN: content delivery network; TTL: time to live; OAC: Origin Access Control; ACM: AWS Certificate Manager; DNS: Domain Name System.
- [Route 53 Developer Guide](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/)
- [CloudFront Developer Guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/)
- [CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [Route 53 pricing](https://aws.amazon.com/route53/pricing/)
- [CloudFront pricing](https://aws.amazon.com/cloudfront/pricing/)
