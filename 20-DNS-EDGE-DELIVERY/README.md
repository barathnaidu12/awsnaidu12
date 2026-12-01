# Route 53 and CloudFront

## Route 53
Route 53 is a highly available DNS service and domain registration platform. Hosted zones contain records. Routing policies include simple, weighted, latency, failover, geolocation and geoproximity options.

## CloudFront
CloudFront is a content delivery network that caches content at edge locations. Origins can include S3, load balancers and custom HTTP origins. Origin Access Control can keep an S3 origin private.

## Static website architecture
Viewer → Route 53 alias → CloudFront distribution → private S3 origin via OAC. Attach an ACM certificate in the required Region for CloudFront, configure HTTPS redirect and cache behaviours, then invalidate when needed.

## CLI
```bash
aws route53 list-hosted-zones
aws route53 list-resource-record-sets --hosted-zone-id YOUR_ZONE_ID
aws cloudfront list-distributions
aws cloudfront get-distribution --id YOUR_DISTRIBUTION_ID
```

## Security and troubleshooting
Use TLS, origin restrictions, WAF where appropriate, least-privilege origin access, signed URLs/cookies for restricted content and careful cache policies. Diagnose DNS delegation/TTL, record target, certificate region/name coverage, origin connectivity, OAC policy, cache key and stale objects.

## Interview
Alias vs CNAME; TTL; weighted vs failover routing; CDN cache hit ratio; origin vs edge; invalidation vs versioned assets; OAC vs public bucket.

Docs: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html and https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html
