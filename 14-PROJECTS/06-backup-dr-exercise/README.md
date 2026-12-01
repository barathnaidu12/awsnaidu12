# Project 6 — Backup and Disaster-Recovery Exercise

## Outcome
Create a recovery plan with explicit RPO/RTO objectives, protected backups, an isolated restore path and measured recovery evidence. A backup policy alone is not a DR test.

## Build sequence
1. Select a disposable application and classify data/dependencies.
2. Define business-approved RPO (maximum tolerable data loss) and RTO (maximum recovery duration); record assumptions.
3. Inventory compute, databases, object storage, encryption keys, IAM, DNS, networking, secrets and external dependencies.
4. Configure AWS Backup plans, vault access policies, retention and cross-Region/cross-account copy where appropriate and supported.
5. Protect encryption keys and recovery credentials; ensure the recovery account can decrypt copied backups under controlled policy.
6. Create a recovery runbook with owners, decision authority, communication and rollback.
7. Simulate a failure in a sandbox. Restore into an isolated VPC/account/Region as appropriate.
8. Measure time from declared incident to service validation and calculate actual data-loss window from timestamps.
9. Run application integrity checks and dependency tests; record gaps and remediation owners.
10. Repeat after remediation.

## Evidence
Record policy and recovery point IDs, source/target Region, restore timestamps, measured RPO/RTO, checksums or application consistency checks, access logs and test sign-off. Redact account IDs and customer data.

## Safety and cost
Cross-Region copies, backup storage, restore resources, KMS and data transfer incur costs. Do not delete source backups until retention and legal requirements are reviewed. Clean up only temporary restore infrastructure after evidence is saved. Never claim an RTO/RPO target was achieved without timed restore evidence.