# Amazon RDS and Amazon DynamoDB — Relational and NoSQL Databases

## 1. Learning objectives
Compare relational and key-value/document data models; choose an engine and deployment option; understand RDS networking, backups, replicas and Multi-AZ; model DynamoDB partition/sort keys and indexes; operate both services safely.

Prerequisites: SQL basics, JSON, VPC private subnets, IAM and application connection strings.

## 2. Service definitions
**Amazon RDS** is a managed relational database service for supported engines including PostgreSQL, MySQL, MariaDB, Oracle, SQL Server and Amazon Aurora. AWS automates infrastructure tasks such as provisioning, backups and maintenance, while you still manage schemas, queries, access, tuning and application behaviour.

**Amazon DynamoDB** is a managed serverless key-value and document database. It is designed for predictable low-latency access at scale when data is modelled around partition keys, sort keys and known access patterns.

## 3. Analogy and limitations
RDS resembles a managed library with structured tables, relationships and SQL queries. DynamoDB resembles a labelled parcel system where a well-designed key quickly locates an item. These analogies are not substitutes for understanding transaction semantics, indexing, consistency and capacity.

## 4. When to choose which
Choose RDS when you need relational joins, complex SQL, constraints, established relational applications or multi-row transactions. Choose DynamoDB when access patterns are known, scale/throughput requirements are high, and the data can be modelled around keys and indexes. Neither is universally faster or cheaper; workload shape, data model, request rate, consistency and operational needs decide.

## 5. RDS concepts
- DB instance and DB cluster: compute/database deployment constructs; Aurora uses clusters and instances.
- Engine/version: database software and supported major/minor version.
- DB subnet group: subnets across AZs where database network interfaces may be placed.
- VPC security group: controls inbound/outbound network access.
- Parameter group: engine configuration; option groups apply engine-specific features where relevant.
- Storage: General Purpose SSD or Provisioned IOPS options depending on engine/region; review limits and pricing.
- Automated backups: point-in-time recovery within configured retention; manual snapshots persist until deleted.
- Multi-AZ: high availability with standby/failover design; not the same as read scaling.
- Read replica: asynchronous replication for read scaling and some DR patterns; engine-specific behaviour applies.
- Maintenance window: scheduled maintenance opportunity.
- Secrets Manager integration: manage database credentials and rotation patterns.

## 6. RDS architecture and lifecycle
Application in private subnets → RDS endpoint → DB subnet group across AZs → storage and backup service. The database should normally be private and accept traffic only from the application security group. During Multi-AZ failover, the endpoint is retained while the underlying primary role changes; clients must reconnect and tolerate transient errors.

## 7. RDS deployment choices
- Single-AZ: lower-cost development/small workloads; no AZ standby.
- Multi-AZ DB instance: high availability with standby; standby is not ordinarily a read endpoint.
- Multi-AZ DB cluster: supported engines/configurations with multiple instances and reader endpoint.
- Aurora: MySQL/PostgreSQL-compatible managed relational database architecture with cluster storage and reader endpoints.
- Read replicas: offload read workloads; replication lag and promotion behaviour matter.
- RDS Proxy: connection pooling and improved connection management for supported engines, useful for bursty serverless workloads.

## 8. DynamoDB concepts
- Table, item and attribute: collection, record and field.
- Partition key: determines item distribution; hot keys can throttle partitions.
- Sort key: orders related items within a partition and enables range queries.
- Query: efficient key-based retrieval; Scan reads broadly and is usually more expensive.
- GSI: global secondary index with alternate key schema and separate index capacity/storage.
- LSI: local secondary index sharing a table partition key, with creation-time constraints.
- On-demand capacity: request-based billing and automatic scaling for variable workloads.
- Provisioned capacity: configured read/write capacity units; autoscaling can adjust.
- DAX: in-memory cache for read-heavy workloads with compatible access patterns.
- TTL: asynchronous item expiration attribute.
- Streams: change records for downstream processing.
- Transactions: ACID operations across supported items/tables with limits.
- PITR: point-in-time recovery; on-demand backups are also available.

## 9. DynamoDB request path
Application → IAM-authorised API → table/index partition-key routing → item read/write → optional Streams event → Lambda/EventBridge consumer. Design keys to distribute load; avoid one tenant or status value becoming a hot partition.

## 10. Console labs
**RDS:** create a DB subnet group across private subnets; create a test PostgreSQL instance with public access disabled; attach a security group allowing TCP 5432 only from the app security group; store credentials in Secrets Manager; connect from a controlled client in the VPC; create a test table; verify automated backup settings; delete the lab DB and snapshots when no longer needed.

**DynamoDB:** create a table with partition key PK (String) and sort key SK (String); insert a few items; query one PK and a sort-key range; create a GSI for a second access pattern; enable PITR; inspect Streams only if the lab needs event processing.

## 11. CLI examples
    aws rds describe-db-instances --region ap-south-1
    aws rds describe-db-snapshots --db-instance-identifier LAB_DB --region ap-south-1
    aws dynamodb describe-table --table-name LabTable --region ap-south-1
    aws dynamodb put-item --table-name LabTable --item '{"PK":{"S":"USER#1"},"SK":{"S":"PROFILE"},"name":{"S":"Demo"}}' --region ap-south-1
    aws dynamodb get-item --table-name LabTable --key '{"PK":{"S":"USER#1"},"SK":{"S":"PROFILE"}}' --consistent-read --region ap-south-1

Use a profile with least privilege. CLI output verifies control-plane state; it does not prove application-level recovery or performance.

## 12. Application connection patterns
For RDS, use a connection pool, TLS, parameterised SQL and bounded retry logic. Avoid opening a new DB connection for every request. For Lambda, consider RDS Proxy. For DynamoDB, use AWS SDK credential providers and Query operations against known keys; avoid broad scans on request paths.

## 13. Terraform example
    resource "aws_db_subnet_group" "private" {
      name       = "app-db-subnets"
      subnet_ids = var.private_subnet_ids
    }

    resource "aws_db_instance" "lab" {
      identifier              = "rds-lab"
      engine                  = "postgres"
      instance_class          = "db.t4g.micro"
      allocated_storage      = 20
      db_name                 = "appdb"
      username                = var.db_username
      password                = var.db_password
      db_subnet_group_name    = aws_db_subnet_group.private.name
      vpc_security_group_ids  = [var.db_security_group_id]
      publicly_accessible     = false
      storage_encrypted       = true
      backup_retention_period = 7
      skip_final_snapshot     = false
      final_snapshot_identifier = "rds-lab-final"
    }

Treat credentials as sensitive inputs from a secure pipeline, not committed tfvars. Validate engine/class availability and provider requirements for the chosen Region. For DynamoDB, define explicit key schema, billing mode, encryption, PITR and deletion protection as appropriate.

## 14. Project: application data tier
Deploy a stateless API in private application subnets. Store transactional relational data in private Multi-AZ RDS; store high-volume session/preferences or event state in DynamoDB only when access patterns fit. Retrieve DB credentials from Secrets Manager, use connection pooling, publish DB metrics/alarms and test failover/reconnection. Define backup retention and run restore drills.

## 15. Security
Use private subnets, no public DB endpoint, narrow security-group sources, TLS, encryption at rest, KMS controls, Secrets Manager, least-privilege database users, IAM authentication where supported, audit logging and patch/version planning. DynamoDB should use IAM fine-grained access where appropriate, encryption, PITR and resource policies carefully. Never embed credentials in source or container images.

## 16. Monitoring
RDS: CPU, free memory, free storage, connections, read/write latency, IOPS, replica lag, deadlocks, failover and Performance Insights/Database Insights as available. DynamoDB: consumed capacity, throttled requests, system errors, latency, conditional failures, hot partition indicators, stream iterator age and GSI capacity.

## 17. Troubleshooting
1. RDS connection timeout: check DNS endpoint, subnet route, security group, NACL, port and client network path.
2. RDS authentication failure: validate username/secret rotation, database grants, TLS and engine authentication settings.
3. Too many connections: pool connections, inspect leaks, scale/proxy carefully and review DB limits.
4. High query latency: inspect query plan, indexes, locks, I/O and Performance Insights.
5. Failover interruption: implement reconnect with bounded exponential backoff and idempotent transaction handling.
6. DynamoDB throttling: inspect hot keys, capacity mode, GSI capacity and request distribution.
7. DynamoDB query returns no data: verify exact key types/values and whether you need Query rather than Scan.
8. Unexpected RDS cost: check instance uptime, storage, IOPS, backups, snapshots, data transfer and Multi-AZ deployment.

## 18. Backup and DR
RDS automated backups support point-in-time restore within retention; manual snapshots can be retained independently. Test restore to a new instance and measure RTO/RPO. Cross-Region snapshot copy or replicas may support DR depending on engine. DynamoDB PITR and on-demand backups provide recovery options; restore creates a new table and needs downstream integration checks.

## 19. Cost and performance
RDS cost includes instance hours, storage, IOPS, backup storage beyond allowances, data transfer and optional features. Right-size, use appropriate storage, tune queries and schedule dev resources. DynamoDB cost depends on request/capacity mode, item size, indexes, streams, backups and data transfer. Model access patterns before selecting keys/indexes.

## 20. Interview Q&A
**Q1. Multi-AZ vs read replica?** Multi-AZ is primarily HA/failover; read replicas are primarily read scaling and may support DR.
**Q2. Why private RDS?** Reduce exposure; only app tiers should reach the DB port.
**Q3. What is a DB subnet group?** Set of subnets RDS uses for DB network placement.
**Q4. What causes DynamoDB hot partitions?** Skewed partition-key traffic concentrating requests on a small key range.
**Q5. Query vs Scan?** Query uses key conditions; Scan reads items across a table/index and should be limited.
**Q6. What is a GSI?** An index with an alternate partition/sort key schema.
**Q7. What is PITR?** Restore to a selected point within the supported recovery window.
**Q8. Why use RDS Proxy?** Pool/manage database connections, especially for bursty clients.

## 21. Exercises
- Deploy private PostgreSQL RDS and connect from a VPC client.
- Create an automated backup and restore to a new DB.
- Create DynamoDB PK/SK table and implement three access patterns.
- Add a GSI and compare Query behaviour.
- Enable PITR and perform a restore exercise.
- Simulate a connection interruption and implement safe retry.

## 22. Production checklist and glossary
Checklist: private networking; TLS; encryption; secrets rotation; least privilege; backup/PITR; restore test; Multi-AZ/replica decision; query/index review; alarms; patch plan; cost review.
Glossary: HA = high availability; PITR = point-in-time recovery; GSI = global secondary index; LSI = local secondary index; RPO = recovery point objective; RTO = recovery time objective.

Official docs: [RDS User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/), [DynamoDB Developer Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/), [RDS pricing](https://aws.amazon.com/rds/pricing/), [DynamoDB pricing](https://aws.amazon.com/dynamodb/pricing/).