# AWS Security Foundations — Identity, Network, Data, Detection and Response

## 1. Learning objectives
Build a layered AWS security baseline; understand the shared responsibility model; protect identities and workloads; encrypt data; detect threats; investigate findings; and practise a safe incident-response workflow. Prerequisites: IAM, VPC, EC2, S3 and CloudTrail fundamentals.

## 2. Shared responsibility model
AWS is responsible for security **of** the cloud: physical facilities, hardware, networking and managed-service infrastructure. Customers are responsible for security **in** the cloud according to the service: data classification, identity permissions, network configuration, operating-system patching on EC2, application security, encryption choices and backup configuration. Responsibility shifts with abstraction: on EC2 you manage the guest OS; with a managed database AWS operates more of the platform, but you still manage access, data and configuration.

## 3. Security architecture: defence in depth
    Workforce identity / federation / MFA
                 |
        IAM roles + least privilege
                 |
    Account guardrails (SCPs / Control Tower)
                 |
    Network segmentation (VPC / SG / NACL / endpoints)
                 |
    Workload hardening + patching + image scanning
                 |
    Data protection (KMS / TLS / S3 controls / backups)
                 |
    Detection (CloudTrail / GuardDuty / Config / Inspector)
                 |
    Findings (Security Hub) → incident response → recovery

No single control is sufficient. Preventive, detective, responsive and recovery controls should reinforce each other.

## 4. Identity security
- Prefer IAM Identity Center or a corporate identity provider for workforce access; use federation and temporary credentials.
- Require MFA for privileged access and protect the root user with strong MFA and monitored recovery channels.
- Use IAM roles for EC2, Lambda, ECS, EKS and cross-account access instead of long-lived access keys.
- Grant only required actions on required resources; use conditions such as aws:RequestedRegion, resource tags and source identity where appropriate.
- Review trust policies separately from permission policies. A role trust policy controls who may assume the role; the permissions policy controls what the assumed role may do.
- Explicit deny overrides allow. Permissions boundaries, session policies, SCPs and resource policies can further restrict effective permissions.
- Review access with IAM Access Analyzer and remove unused credentials/permissions through a controlled change process.

Example least-privilege S3 read policy (replace the bucket and prefix):
    {
      "Version": "2012-10-17",
      "Statement": [{
        "Effect": "Allow",
        "Action": ["s3:GetObject"],
        "Resource": "arn:aws:s3:::example-private-bucket/reports/*"
      }]
    }
This policy does not grant ListBucket. Add only the exact list permission and bucket ARN if the application needs to list keys.

## 5. Network security
Use private subnets for application/data tiers when possible. Security groups are stateful, resource/ENI-level controls; network ACLs are stateless subnet-level controls. Restrict administrative access through Systems Manager Session Manager, VPN or approved bastions. Use VPC endpoints for private service access where suitable. Segment production, non-production and shared services; validate both forward and return paths. Security groups should reference peer security groups for tier-to-tier traffic rather than broad CIDRs when feasible.

## 6. Data protection and encryption
Classify data and define retention, residency and deletion requirements. Use TLS for data in transit and service encryption at rest. Understand the difference between SSE-S3, SSE-KMS and client-side encryption. KMS key policies, IAM policies and grants all affect cryptographic access. Separate key administrators from key users; protect backups and replicas; test recovery before relying on encryption key deletion or rotation. Never store credentials in Git, AMIs, user data, container images, logs or unencrypted Terraform variables.

## 7. Important AWS security services
- **GuardDuty:** threat detection using supported AWS data sources and findings; it detects suspicious activity but does not automatically prove compromise.
- **Inspector:** vulnerability management for supported compute, container images and other covered resources; prioritise findings using exposure and business context.
- **Security Hub:** aggregates and prioritises security findings and posture checks; it is not a replacement for investigating source findings.
- **AWS Config:** records resource configuration and evaluates rules/conformance packs; it is not a real-time network firewall.
- **Macie:** discovers and helps protect sensitive data in S3.
- **WAF:** filters HTTP(S) requests using managed/custom rules; tune rules to reduce false positives.
- **Shield:** DDoS protection; understand Standard vs Advanced capabilities and response commitments.
- **CloudTrail:** records AWS API activity for governance and investigation.
- **IAM Access Analyzer:** identifies unintended access paths and helps validate policies.
Enable only the features needed, in the intended accounts and Regions, and confirm service coverage/charges before rollout.

## 8. Console lab: build a small security baseline
1. In a sandbox account, enable MFA for the administrative identity and avoid daily root use.
2. Create a least-privilege role for a test workload; attach only the required policy.
3. Create a private S3 bucket with Block Public Access, bucket-owner-enforced ownership, encryption and versioning.
4. Enable a multi-Region or organisation CloudTrail design appropriate to the account structure; protect the destination bucket.
5. Enable GuardDuty in a test account/Region and inspect the findings page. Do not generate attack traffic against real systems.
6. Review Security Hub standards and AWS Config recording/rules where available.
7. Create a budget alert and inspect service pricing before enabling optional paid features.
8. Record the configuration and remove only disposable lab resources after confirming retention needs.

## 9. CLI investigation commands
    aws sts get-caller-identity
    aws iam get-account-summary
    aws cloudtrail lookup-events --max-results 20
    aws guardduty list-detectors --region ap-south-1
    aws guardduty list-findings --detector-id DETECTOR_ID --region ap-south-1
    aws securityhub get-findings --region ap-south-1 --max-results 10
    aws configservice describe-configuration-recorders --region ap-south-1
    aws inspector2 list-findings --region ap-south-1
Use a profile with read-only investigation permissions where possible. Some commands require detector IDs or service enablement; an empty result does not necessarily mean the account is secure.

## 10. Threat detection and investigation workflow
1. Validate the finding source, severity, timestamp, account and Region.
2. Identify affected principal, resource, network path and data classification.
3. Correlate GuardDuty/Security Hub findings with CloudTrail events, VPC Flow Logs, DNS/network logs, workload logs and change history.
4. Determine whether activity is expected, misconfigured or potentially malicious.
5. Preserve relevant evidence and record a timeline before destructive remediation.
6. Contain with the narrowest safe action: revoke/disable a credential, isolate an instance, restrict a security group or block a path only after impact assessment.
7. Eradicate the cause, rotate affected secrets carefully, patch/rebuild from trusted images and validate integrity.
8. Recover from known-good state and monitor for recurrence.
9. Document root cause, customer impact, control gaps and follow-up owners.

## 11. Security automation and guardrails
Use AWS Organizations SCPs for maximum-permission guardrails, not as grants. Use Config rules/conformance packs for configuration evaluation. Use EventBridge to route relevant findings to a ticketing/response workflow and Systems Manager Automation or Lambda for carefully scoped actions. Require approval for high-impact operations such as account-wide access changes, network isolation or key deletion. Log the initiating identity, policy decision, action, result and verification.

## 12. Terraform security patterns
    resource "aws_s3_bucket_public_access_block" "private" {
      bucket                  = aws_s3_bucket.data.id
      block_public_acls       = true
      block_public_policy     = true
      ignore_public_acls      = true
      restrict_public_buckets = true
    }

    resource "aws_s3_bucket_server_side_encryption_configuration" "data" {
      bucket = aws_s3_bucket.data.id
      rule {
        apply_server_side_encryption_by_default {
          sse_algorithm = "AES256"
        }
      }
    }
Production modules should also define versioning, lifecycle, logging, KMS where required, IAM and monitoring. Pin provider versions and review the plan for public exposure or destructive replacement.

## 13. Monitoring and audit
Protect CloudTrail logs from alteration, centralise logs in a dedicated account where appropriate, enable log validation where required and set retention. Monitor privileged role assumptions, root activity, policy changes, public resource exposure, disabled security services, unusual API calls and key policy changes. Alert routing must have an owner and tested response path; an alarm nobody receives is not an effective control.

## 14. Common troubleshooting
- **AccessDenied despite IAM allow:** inspect explicit denies, trust policy, SCP, permissions boundary, session policy, resource policy, VPC endpoint policy and KMS key policy.
- **GuardDuty has no findings:** verify detector/service status, Region, account coverage, data-source/feature configuration and time window; no finding is not proof of no threat.
- **Security Hub shows control failed:** inspect the underlying resource and source finding; verify the control is applicable and the resource has been remediated.
- **Config has no history:** verify recorder status, recording scope, delivery channel, permissions and Region.
- **Inspector has no coverage:** check supported resource type, agent/scan prerequisites, account/Region enablement and permissions.
- **WAF blocks valid users:** inspect sampled requests/logs, rule labels and managed-rule false positives; add a narrow scope-down or exception and test.
- **KMS decrypt denied:** check key state, key policy, IAM, grants, encryption context and caller account/Region.
- **CloudTrail event missing:** check event category, selector, account/Region, trail status and delivery delay.

## 15. Availability, backup and recovery
Security logs and evidence are operational data: protect them with separate access roles, encryption, retention and recovery controls. Back up critical configuration and test restoration of workloads and keys. A compromised account may affect backups if they share administrative credentials; use separate accounts and protected vault controls for critical recovery points.

## 16. Cost and performance
Security services can charge by account, Region, data volume, resource scanned, finding or request. CloudTrail data events, log ingestion, GuardDuty protection plans, Inspector coverage, Security Hub, WAF rules/requests and Macie scans can affect spend. Start with a defined coverage objective, estimate cost, enable budgets and review usage. Do not disable a critical control solely to reduce cost without risk approval.

## 17. Interview questions and answers
**Q1. What is shared responsibility?** AWS secures the underlying cloud; customers secure identities, data, workloads and configurations according to the service used.

**Q2. GuardDuty vs Security Hub?** GuardDuty detects suspicious activity and produces findings; Security Hub aggregates findings and security posture across sources.

**Q3. Inspector vs Macie?** Inspector focuses on vulnerabilities/exposure for supported workloads; Macie discovers sensitive data in S3.

**Q4. WAF vs Shield?** WAF filters web requests at the application layer; Shield provides DDoS protection.

**Q5. Config vs CloudTrail?** Config records resource configuration state and evaluates rules; CloudTrail records API activity and who performed actions.

**Q6. Why use roles instead of access keys?** Roles provide temporary credentials and reduce long-lived secret exposure.

**Q7. What is defence in depth?** Multiple preventive, detective, responsive and recovery controls so one failed control does not expose the entire workload.

**Q8. What is an SCP?** An Organizations policy that sets the maximum permissions available in member accounts; it does not grant permissions.

**Q9. How do you respond to a compromised access key?** Preserve evidence, identify usage, disable/revoke the credential safely, assess affected resources, rotate dependent secrets, remediate persistence and monitor.

## 18. Hands-on exercises
- Create a read-only role scoped to one S3 prefix and test both allowed and denied actions.
- Configure a private encrypted S3 bucket and verify public access is blocked.
- Enable CloudTrail and find a test IAM change in event history.
- Enable GuardDuty in a sandbox and document finding fields and triage steps.
- Create a Config rule for a required resource setting and remediate a test violation.
- Review Inspector findings for a supported test workload.
- Create a WAF web ACL in count mode first; inspect sampled requests before moving to block.
- Write an incident runbook for a leaked access key and rehearse the decision points.

## 19. Production security checklist
Identity: MFA/federation, no routine root use, temporary credentials, least privilege, reviewed trust policies.
Network: private tiers, restricted ingress/egress, controlled admin access, segmented accounts and VPCs.
Data: classification, TLS, encryption, key separation, retention, tested backups.
Detection: CloudTrail, GuardDuty, Config, Inspector and Security Hub coverage with owners.
Response: on-call, evidence preservation, containment approvals, recovery runbooks and exercises.
Governance: SCP guardrails, exception expiry, cost budgets, asset inventory and periodic access reviews.

## 20. Glossary and official references
- SCP: Service Control Policy; MFA: multi-factor authentication; WAF: Web Application Firewall; DDoS: distributed denial of service; KMS: Key Management Service; CSPM: cloud security posture management.
- [AWS Security documentation](https://docs.aws.amazon.com/security/)
- [AWS Well-Architected Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)
- [IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [GuardDuty](https://docs.aws.amazon.com/guardduty/latest/ug/)
- [Security Hub](https://docs.aws.amazon.com/securityhub/latest/userguide/)
- [Inspector](https://docs.aws.amazon.com/inspector/latest/user/what-is-inspector.html)
- [AWS Config](https://docs.aws.amazon.com/config/latest/developerguide/)
- [AWS WAF](https://docs.aws.amazon.com/waf/latest/developerguide/)
