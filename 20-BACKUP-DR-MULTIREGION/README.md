# AWS Backup, Disaster Recovery and Multi-Region Architecture

## 1. Learning objectives
Define RPO/RTO, choose a DR strategy, build backup policies, protect recovery points, plan cross-account/Region copies, restore dependencies and run measurable recovery exercises.

## 2. Recovery vocabulary
- RPO: maximum tolerable data loss measured in time.
- RTO: target time to restore service.
- Backup: retained point-in-time recovery copy.
- Replication: copies changes to another system/Region and may also copy corruption/deletion.
- High availability: remain available through component failure.
- Disaster recovery: restore service after a major outage/site/Region loss.
A successful backup job does not prove an application can recover. Test identity, networking, secrets, DNS, quotas, capacity and data integrity.

## 3. AWS Backup architecture
AWS Backup centralizes backup plans, rules, selections, vaults, lifecycle, copy actions and restore workflows for supported services. A plan defines schedule/retention/copy; a selection chooses resources by ARN or tags; a vault stores recovery points. Consider vault access policies, KMS encryption and Vault Lock.
Vault Lock can enforce retention/immutability. Understand governance vs compliance mode and lock behaviour before enabling; retention settings can prevent deletion until expiry.

## 4. Backup policy workflow
1. Inventory data, owners and dependencies.
2. Classify workload criticality and retention obligations.
3. Set RPO/RTO per workload.
4. Select supported resources and consistency requirements.
5. Define frequency, retention and lifecycle.
6. Copy critical recovery points to another account/Region.
7. Protect vault and KMS administration.
8. Alert on failed jobs and stale recovery points.
9. Restore periodically and record measured recovery times.

## 5. Console lab
In a sandbox account create a vault and backup plan with lab-appropriate schedule/retention. Assign a disposable resource using a tag, run backup and inspect the recovery point. Restore to an isolated test environment and validate data. Delete only disposable lab resources after reviewing retention/dependencies.

## 6. CLI examples
    aws backup list-backup-vaults
    aws backup list-backup-plans
    aws backup list-backup-jobs
    aws backup list-recovery-points-by-backup-vault --backup-vault-name VAULT_NAME
    aws backup describe-backup-job --backup-job-id JOB_ID
    aws backup list-restore-jobs
Use the correct account/Region and IDs returned by earlier commands.

## 7. Terraform starter
    resource "aws_backup_vault" "critical" {
      name = "critical-workload-vault"
    }
    resource "aws_backup_plan" "daily" {
      name = "daily-protected-workloads"
      rule {
        rule_name         = "daily"
        target_vault_name = aws_backup_vault.critical.name
        schedule          = "cron(0 2 * * ? *)"
        lifecycle {
          delete_after = 35
        }
      }
    }
A complete design also needs an IAM role trusted by AWS Backup, resource selection, KMS decisions, copy actions, vault policy, notifications and restore permissions. Validate service/resource support and provider version.

## 8. DR strategies
1. Backup and restore: low standby cost; slower recovery while infrastructure is created.
2. Pilot light: core data/services are replicated or pre-created; remaining compute is provisioned during recovery.
3. Warm standby: reduced-capacity but functional environment runs in recovery Region.
4. Multi-site active/active: multiple sites serve traffic; highest cost/complexity, especially data consistency.
Choose based on business impact, RPO/RTO, data replication semantics, operational maturity and budget.

## 9. Multi-Region architecture
    Primary Region                    Recovery Region
    application / VPC                 scaled application / VPC
    database primary  ─ replication → replica / restored DB
    S3 / artifacts     ─ replication → S3 / artifacts
    backup vault       ─ copy        → backup vault
    DNS / health checks ─ failover plan → recovery endpoint
Inventory AMIs/images, ECR images, IaC, secrets, KMS keys, certificates, IAM roles, DNS, network, quotas, service endpoints, monitoring and third-party integrations. Services differ in regional/global scope and replication behaviour; validate each dependency.

## 10. Failover and failback
Define who declares disaster, how writes are stopped/fenced, how data is promoted/restored, how compute is deployed, how integrity is checked and traffic is shifted. Prevent split-brain writes. Failback requires controlled data reconciliation and traffic transition; it is not merely reversing DNS.

## 11. Security and monitoring
Use separate backup accounts where appropriate, cross-account vault policies, least-privilege roles, MFA-protected administration, KMS key protection and immutable retention. Monitor job success/failure, copy completion, recovery point age, restore duration, restore validation and coverage. Alert when recovery points exceed workload RPO.

## 12. Troubleshooting
- Backup job fails: inspect resource support, service role, KMS grants, resource state and quota.
- Copy fails: validate destination account/Region, vault policy, key permissions and supported copy path.
- Restore denied: check restore role, resource permissions and KMS key policy.
- Restored DB fails: verify engine/version, subnet, security groups, parameters and storage.
- App fails after restore: check secrets, DNS, IAM, certificates, endpoints and dependency order.
- RPO missed: inspect schedule, job duration, replication lag and copy completion.
- Vault Lock prevents deletion: verify intended retention/mode and use documented governance.
- Failover creates conflicts: stop writes, fence old primary and follow reconciliation plan.

## 13. Cost and interview questions
Costs may include backup storage, lifecycle tiers, cross-Region/account copies, restores, KMS, transfer and standby compute. Retain only required recovery points while meeting compliance.
Interview: RPO vs RTO; backup vs replication; Multi-AZ vs Multi-Region; pilot light vs warm standby; immutable backup; split brain; why separate backup account; why restore testing matters.

## 14. Exercises and production checklist
Create a backup plan; copy a recovery point cross-Region/account; restore a test workload; measure RPO/RTO; simulate DNS cutover in non-production; document failback.
Checklist: asset inventory; workload RPO/RTO; coverage; cross-account copy; key recovery; immutable retention; restore test; application validation; DNS plan; fencing; failback; owner/communications; cost review.

Official docs: [AWS Backup](https://docs.aws.amazon.com/aws-backup/latest/devguide/), [DR on AWS](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/), [Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html).