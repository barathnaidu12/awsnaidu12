# AWS Security Foundations

## Security layers
Identity and access, network boundaries, data protection, detection, vulnerability management, incident response, governance and resilience must work together.

## Important services
- KMS: managed cryptographic keys and key policies.
- Secrets Manager: secret storage, rotation integrations and retrieval.
- Systems Manager Parameter Store: configuration and parameter storage.
- GuardDuty: threat detection.
- Inspector: vulnerability and exposure findings.
- Security Hub: security posture aggregation.
- AWS Config: resource configuration history and compliance evaluation.
- WAF and Shield: web application and DDoS protections.

Availability, supported Regions and pricing vary by service. Check official documentation.

## Baseline checklist
1. MFA for privileged identities; protect root.
2. Prefer roles and temporary credentials.
3. Apply least privilege and review unused permissions.
4. Encrypt sensitive data in transit and at rest.
5. Keep S3 Block Public Access enabled by default.
6. Enable CloudTrail and centralise security logs.
7. Patch workloads and scan images/dependencies.
8. Test backups and incident response procedures.

## Incident workflow
Detect → triage → scope identities/resources → contain safely → preserve evidence → eradicate → recover → review. Do not destroy evidence or rotate credentials blindly without understanding workload impact.

## Interview
Explain encryption at rest vs in transit, KMS key policy vs IAM policy, secrets rotation, GuardDuty vs Security Hub, WAF vs Shield and shared responsibility.

Docs: https://docs.aws.amazon.com/security/
