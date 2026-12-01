# Amazon RDS and Relational Databases

## Purpose
Amazon RDS manages common relational database engines and operational tasks such as provisioning, backups, patching options, monitoring and failover capabilities. Aurora is a separate managed relational database offering compatible with selected engines.

## Architecture
Application in private subnets → database endpoint → RDS instance/cluster in DB subnet group. Security groups should allow database traffic only from approved application tiers.

## Console lab
1. Create a DB subnet group spanning private subnets in multiple AZs.
2. Create a small non-production database with encryption and automated backups enabled.
3. Disable public accessibility.
4. Restrict the DB security group to the application security group and database port.
5. Store credentials in Secrets Manager rather than source code.
6. Connect from an approved client and run a simple query.
7. Test a backup/restore in a disposable environment, then delete the database and snapshots as appropriate.

## CLI
```bash
aws rds describe-db-instances
aws rds describe-db-snapshots
aws rds describe-db-subnet-groups
```

## High availability and scaling
Multi-AZ deployments focus on availability/failover; read replicas focus on read scaling and replication use cases. They are not interchangeable. Understand engine-specific failover, replication lag, storage autoscaling and connection limits.

## Monitoring and troubleshooting
Review CPU, freeable memory, storage, connections, read/write latency, IOPS, replica lag and events. Diagnose security-group reachability, DNS, TLS, credentials, engine logs, connection pool exhaustion, storage pressure and maintenance/failover events.

## Security
Private subnets, least-privilege network access, encryption, managed credentials, TLS, patch windows, backups, deletion protection and audited access.

Interview: Multi-AZ vs read replica; RDS vs self-managed DB on EC2; parameter vs option groups; automated backups vs snapshots; failover and connection pooling.

Docs: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html
