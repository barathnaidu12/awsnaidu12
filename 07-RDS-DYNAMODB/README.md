# Amazon RDS and DynamoDB

## Service selection
RDS is managed relational database infrastructure for SQL engines. DynamoDB is a managed key-value/document database designed around access patterns and partition keys.

## RDS architecture and lab
RDS manages database provisioning, backups, patching options, monitoring and recovery. Multi-AZ is primarily a high-availability/failover capability; read replicas address read scaling and replication use cases.

1. Create a DB subnet group using private subnets in at least two AZs.
2. Permit database traffic only from the application security group.
3. Create a small non-production database with encryption and automated backups.
4. Keep it private and store credentials in Secrets Manager.
5. Connect from an authorized application host, run a schema migration and test restore.
6. Delete the lab only after confirming that no data must be retained.

~~~bash
aws rds describe-db-instances
aws rds describe-db-snapshots
aws rds describe-db-events
~~~

Terraform starter:
~~~hcl
resource "aws_db_subnet_group" "app" {
  name       = "app-db-subnets"
  subnet_ids = var.private_subnet_ids
}

resource "aws_db_instance" "app" {
  identifier                = "app-lab-db"
  engine                    = "postgres"
  instance_class            = var.db_instance_class
  allocated_storage         = 20
  storage_encrypted         = true
  db_subnet_group_name      = aws_db_subnet_group.app.name
  vpc_security_group_ids    = [aws_security_group.db.id]
  publicly_accessible       = false
  backup_retention_period   = 7
  deletion_protection       = true
  skip_final_snapshot       = false
  final_snapshot_identifier = "app-lab-final-snapshot"
}
~~~
Supply credentials securely; never hardcode passwords in source or Terraform outputs/state.

## DynamoDB architecture and lab
A table has a partition key and optional sort key. Secondary indexes support alternate query patterns. On-demand capacity suits variable traffic; provisioned capacity with auto scaling suits measured predictable demand. TTL, streams, transactions, point-in-time recovery and global tables solve distinct requirements.

1. Write down access patterns before designing keys.
2. Create a table with partition and sort keys that support those patterns.
3. Enable point-in-time recovery and encryption.
4. Put an item, query by key and test conditional writes.
5. Add a GSI only for a defined alternate access pattern.

~~~bash
aws dynamodb list-tables
aws dynamodb describe-table --table-name Orders
aws dynamodb get-item --table-name Orders --key '{"PK":{"S":"CUSTOMER#123"},"SK":{"S":"ORDER#2026-01"}}'
~~~

Terraform starter:
~~~hcl
resource "aws_dynamodb_table" "orders" {
  name         = "orders-lab"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "PK"
  range_key    = "SK"
  attribute {
    name = "PK"
    type = "S"
  }
  attribute {
    name = "SK"
    type = "S"
  }
  point_in_time_recovery { enabled = true }
  server_side_encryption { enabled = true }
}
~~~

## Security, monitoring and troubleshooting
Use private network paths for RDS, TLS, KMS encryption, Secrets Manager and narrowly scoped security groups. For DynamoDB, scope IAM to required tables and indexes. Monitor RDS CPU, storage, connections, latency and replica lag; monitor DynamoDB throttles, consumed capacity and system errors. Troubleshoot DNS, subnet groups, security groups, credentials, connection limits, hot partitions, key schema, throttling and IAM denials.

## Interview checkpoints and exercises
Explain relational vs NoSQL, Multi-AZ vs read replica, connection pooling, partition-key design, hot partitions, GSI vs LSI, consistency, transactions and capacity modes. Restore an RDS snapshot into a test instance and compare the same order lookup implemented with RDS and DynamoDB.
