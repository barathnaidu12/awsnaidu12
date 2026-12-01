# Route 53 and CloudFront

## Route 53
Route 53 provides DNS hosting, domain registration and health-check/routing capabilities. Hosted zones contain records such as A/AAAA, CNAME, MX and TXT. Routing policies include simple, weighted, latency-based, failover, geolocation/geoproximity and multivalue answer.

### Lab
1. Use a domain you control and create a public hosted zone.
2. Confirm the hosted zone before changing registrar name servers.
3. Create an alias record to a supported AWS endpoint.
4. Validate resolution using dig and more than one resolver.
5. If testing failover, understand DNS caching and TTL; failover is not instant.

~~~bash
aws route53 list-hosted-zones
aws route53 list-resource-record-sets --hosted-zone-id "$ZONE_ID"
dig example.com A
~~~

Terraform starter:
~~~hcl
resource "aws_route53_zone" "public" {
  name = var.domain_name
}
~~~

## CloudFront
CloudFront caches and serves content from edge locations using origins such as S3, ALB or custom HTTP servers.

### Lab
1. Choose a private S3 origin using Origin Access Control (OAC), or an ALB/custom origin.
2. Configure cache behavior, allowed methods, compression and origin request policy.
3. Attach an ACM viewer certificate in US East (N. Virginia) for standard CloudFront viewer certificates.
4. Configure alternate domain names and a Route 53 alias.
5. Test HTTPS, cache hits, origin access and invalidation.

~~~bash
aws cloudfront list-distributions
aws cloudfront get-distribution --id "$DISTRIBUTION_ID"
aws cloudfront create-invalidation --distribution-id "$DISTRIBUTION_ID" --paths "/index.html"
~~~

Terraform OAC starter:
~~~hcl
resource "aws_cloudfront_origin_access_control" "site" {
  name                              = "site-oac"
  origin_access_control_origin_type = "s3"
  signing_behavior                  = "always"
  signing_protocol                  = "sigv4"
}
~~~

## Security and operations
Use HTTPS, OAC for private S3 origins, restrictive origin access, WAF where appropriate and careful cache policies. Never publicly cache personalized responses. Monitor cache hit ratio, origin latency, 4xx/5xx, bytes and request counts.

## Troubleshooting and interview prep
Check DNS delegation, record type, TTL, certificate SAN/Region/validation, alternate domain name, origin DNS/TLS, S3 bucket policy/OAC, cache key, origin path and WAF rules. Explain alias vs CNAME, DNS TTL, weighted vs latency routing, CDN caching, invalidation vs versioned assets and OAC vs public S3.
