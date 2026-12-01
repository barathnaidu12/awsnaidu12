# AWS Security Services — GuardDuty, Security Hub, Inspector, WAF, Shield and Config

## 1. Learning objectives
Understand threat detection, security posture aggregation, vulnerability management, web filtering, DDoS protection and configuration compliance. Build a multi-account security operations workflow and triage findings safely.

## 2. Service responsibilities
- GuardDuty: managed threat detection using supported AWS telemetry and threat intelligence.
- Security Hub: aggregates findings and security posture checks across accounts/Regions and integrations.
- Inspector: vulnerability management for supported EC2, ECR container images and other supported compute resources.
- AWS WAF: Layer 7 request filtering for supported web applications/APIs.
- AWS Shield: DDoS protection; Shield Standard is included automatically; Shield Advanced adds paid protections and response features.
- AWS Config: resource configuration history and compliance evaluation.
They complement secure architecture, patching, IAM, logging and incident response; they do not replace them.

## 3. Security operations architecture
    Workload accounts / Regions
      GuardDuty | Inspector | Config | WAF / Shield
                         ↓
           Security Hub delegated administrator
                         ↓
             EventBridge / queue / ticket workflow
                         ↓
          Triage → validate → contain → remediate → verify
Use Organizations and delegated administration where supported. Define account/Region coverage and incident ownership.

## 4. GuardDuty workflow
GuardDuty analyses supported data sources, including CloudTrail management events, VPC Flow Logs and DNS logs, plus optional protection plans. Findings include type, severity, affected resource/principal, Region, timestamps and evidence. A finding is an investigation lead, not automatic proof that a resource should be terminated.
Triage: validate finding and resource; correlate CloudTrail and workload logs; identify owner/criticality; preserve evidence; contain only under an approved runbook; remediate root cause; verify and document.
    aws guardduty list-detectors
    aws guardduty list-findings --detector-id DETECTOR_ID
    aws guardduty get-findings --detector-id DETECTOR_ID --finding-ids FINDING_ID

## 5. Security Hub and Inspector
Security Hub centralizes integrated findings and standards checks. Use delegated administration/central configuration where available. Normalize severity, owner, SLA and suppression expiry. Inspector findings should be prioritized by severity, exploitability, package/image context, network exposure, asset criticality and fix availability. A CVE does not automatically prove exploitability.

## 6. WAF design
A web ACL associates with supported resources such as CloudFront distributions or regional application entry points. Rules include IP sets, match statements, rate-based rules and managed/custom rule groups. Start new rules in Count mode, inspect sampled requests/logs, tune false positives, then switch to Block. Rate thresholds must account for normal traffic and shared NAT users.
Suggested rollout: managed rules in Count → observe labels/samples → tune exclusions → add rate control → enable blocking → monitor. Verify scope and Region; CloudFront-scope WAF has different Region requirements from regional resources.

## 7. Shield and Config
Shield Standard provides baseline DDoS protection automatically. Shield Advanced is paid and adds detection, mitigation visibility and response features. Pair protection with resilient origins, scaling, CloudFront/Route 53/ELB design and application rate limits.
Config records supported resource configuration and evaluates managed/custom rules or conformance packs. Plan recorder coverage, delivery channel, S3/KMS permissions, aggregation and retention. Config is not a packet monitor.

## 8. Console lab
In a sandbox account/Region, enable GuardDuty and review detector coverage. Configure Config recorder and delivery channel with a dedicated role/bucket. Enable Security Hub only after reviewing standards and charges. Associate a WAF web ACL with a test app, set a managed rule group to Count, inspect sampled requests and remove the association after the lab. Never test against systems without authorization.

## 9. CLI discovery
    aws guardduty list-detectors --region ap-south-1
    aws securityhub get-enabled-standards --region ap-south-1
    aws inspector2 list-findings --filter-criteria '{}' --region ap-south-1
    aws configservice describe-configuration-recorders --region ap-south-1
    aws wafv2 list-web-acls --scope REGIONAL --region ap-south-1
Use correct API scope/Region. CloudFront-scope WAF resources use the required global-service Region; verify current documentation before automation.

## 10. Automation, monitoring and KPIs
Route selected findings through EventBridge to a queue/workflow. Enrich with asset owner/environment/exposure, deduplicate and use approval gates. High-impact actions (isolating production, changing security groups, disabling identities) need approved playbooks or human approval.
Track critical/high finding age, time to acknowledge/remediate, recurring findings, account/Region coverage, Config noncompliance, vulnerable assets, WAF allowed/blocked requests and service enablement drift.

## 11. Troubleshooting
- GuardDuty no findings: detector disabled or wrong account/Region; verify supported data-source coverage.
- Security Hub missing accounts: check Organizations integration, delegated admin, enrollment and Region.
- Inspector no coverage: verify supported resource, permissions/agent, image scanning and Region.
- WAF false positives: inspect sampled requests/labels, switch to Count and add narrow exclusions.
- WAF not blocking: verify web ACL association, scope, rule priority/action and traffic path.
- Config not recording: inspect recorder, service-linked role, delivery channel, bucket and KMS policy.
- Findings recur: confirm underlying resource changed and allow evaluation time.
- Automation causes impact: stop workflow, restore known-good configuration and require approval.

## 12. Cost and interview questions
Costs vary by data volume, resource coverage, standards, rule evaluations, request volume, logs and Shield Advanced. Control retention and enable required coverage.
Interview: GuardDuty vs Security Hub (detection vs aggregation); Inspector vs GuardDuty (vulnerability vs threat); WAF vs Shield (L7 filtering vs DDoS); Config vs CloudTrail (configuration history vs API activity); why Count mode; why findings should not blindly trigger termination; delegated administrator.

## 13. Exercises and checklist
Triage a sample finding; design multi-account findings pipeline; build WAF Count-mode lab; write Config compliance use case; prepare vulnerability remediation SLA.
Checklist: account/Region coverage; delegated admin; least privilege; audit retention; findings owner; suppression expiry; WAF tuning; incident runbook; evidence preservation; cost review; rollback test.

Official docs: [GuardDuty](https://docs.aws.amazon.com/guardduty/latest/ug/), [Security Hub](https://docs.aws.amazon.com/securityhub/latest/userguide/), [Inspector](https://docs.aws.amazon.com/inspector/latest/user/), [WAF](https://docs.aws.amazon.com/waf/latest/developerguide/), [Shield](https://docs.aws.amazon.com/waf/latest/developerguide/ddos-overview.html), [Config](https://docs.aws.amazon.com/config/latest/developerguide/).