# AWS Security Services: GuardDuty, Security Hub, Inspector, WAF and Shield

## Service responsibilities
- GuardDuty: managed threat detection using supported AWS data sources and threat intelligence.
- Security Hub: aggregates and prioritizes findings and security posture checks across accounts/Regions and integrated services.
- Inspector: vulnerability management for supported compute workloads and container images.
- AWS WAF: filters HTTP(S) requests using web ACLs, rules and managed/custom rule groups.
- AWS Shield: DDoS protection; Shield Standard is automatically included, while Shield Advanced provides additional protections and response features.
- AWS Config: records resource configuration and evaluates compliance against rules.

These services complement each other; enabling them does not replace secure architecture, patching or incident response.

## Multi-account setup
1. Define security ownership and incident response contacts.
2. Use Organizations and delegated administrator support where available.
3. Enable services in required accounts and Regions.
4. Centralize findings in Security Hub or an appropriate security operations workflow.
5. Configure notifications and ticketing with deduplication and severity mapping.
6. Create runbooks for triage, containment, evidence preservation and recovery.
7. Test with approved simulations and non-production resources.

## GuardDuty
Review detector status, finding type, affected principal/resource, Region, timestamps and evidence. Do not automatically terminate resources solely from a finding without validating impact and response policy.

CLI:
```bash
aws guardduty list-detectors
aws guardduty list-findings --detector-id "$DETECTOR_ID"
aws guardduty get-findings --detector-id "$DETECTOR_ID" --finding-ids "$FINDING_ID"
```

## Security Hub and Inspector
Security Hub findings should be triaged by severity, exploitability, asset criticality and exposure. Inspector findings should be prioritized using package/image or workload context, reachability and remediation availability. Track ownership and closure evidence.

## WAF and Shield
Create a web ACL, associate it with a supported resource, begin with managed rule groups in count mode where appropriate, inspect sampled requests/logs, then move to blocking after tuning. Rate-based rules can mitigate abusive request patterns but need thresholds appropriate to real traffic. Use Shield protections appropriate to application risk and architecture.

## Monitoring and response
Track new critical/high findings, finding age, unresolved exposure, WAF blocked/allowed requests, rate-limit activity and remediation SLA. Preserve CloudTrail, VPC Flow Logs, application logs and relevant snapshots according to incident policy.

## Interview checkpoints
Explain GuardDuty vs Security Hub, Inspector vs vulnerability scanner on a host, WAF vs Shield, managed vs custom WAF rules, detective vs preventive controls, finding aggregation and multi-account security operations.

## Exercises
Enable a supported detector in a lab, inspect findings, configure a WAF web ACL in count mode against a test application, and write a triage runbook. Avoid generating malicious traffic or testing systems without authorization.
