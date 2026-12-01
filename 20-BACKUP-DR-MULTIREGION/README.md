# AWS Backup, Disaster Recovery and Multi-Region Architecture

## Recovery fundamentals
- RPO (Recovery Point Objective): maximum tolerable data loss measured in time.
- RTO (Recovery Time Objective): target time to restore service.
- Backup: recover data to a prior point.
- High availability: keep service running through component failures.
- Disaster recovery: restore service after a larger outage or loss of a Region/site.

Backups do not automatically provide a working recovery environment. Test restoration, dependencies, credentials, DNS, capacity and application consistency.

## AWS Backup
AWS Backup centralizes backup plans, rules, vaults, lifecycle, copy actions and restore workflows for supported services. Vault Lock can provide retention controls and immutability subject to its configuration and governance.

### Lab outline
1. Identify critical resources and data owners.
2. Define RPO/RTO per workload.
3. Create a backup vault and backup plan with retention.
4. Assign resources using tags or explicit selections.
5. Configure cross-account or cross-Region copy where required.
6. Monitor backup jobs and copy jobs.
7. Restore into an isolated test environment and validate application data.

CLI:
```bash
aws backup list-backup-vaults
aws backup list-backup-plans
aws backup list-backup-jobs
aws backup list-recovery-points-by-backup-vault --backup-vault-name "$VAULT"
```

## Disaster recovery strategies
From lower to higher readiness/cost, common patterns include:
1. Backup and restore.
2. Pilot light: core data/services replicated; rest is provisioned during recovery.
3. Warm standby: scaled-down but functional environment running.
4. Multi-site active/active: workloads serve traffic in multiple locations.

Choose using business impact, RPO/RTO, complexity, cost and data consistency requirements.

## Multi-Region architecture
Consider data replication, service availability by Region, encryption keys, secrets, container images/artifacts, networking, quotas, DNS failover, global traffic management, observability and deployment consistency. Not all AWS services or features behave identically across Regions. Some resources are regional; others are global or have global control planes.

## Recovery exercise
1. Document dependencies and recovery sequence.
2. Create a backup and copy it to a recovery Region/account.
3. Restore a non-production copy.
4. Validate data integrity, application health and access controls.
5. Measure actual RPO/RTO and compare to targets.
6. Record gaps, owners and remediation actions.

## Security and monitoring
Use separate backup accounts where appropriate, protect vault policies, restrict deletion, encrypt copies, alert on missed/failed jobs and test break-glass access. Monitor job status, recovery point age, copy completion, restore duration and application-level validation.

## Interview checkpoints
Explain RPO vs RTO, backup vs replication, Multi-AZ vs Multi-Region, pilot light vs warm standby, cross-account backup, immutable backups, DNS failover limitations, consistency and why restore testing is essential.
