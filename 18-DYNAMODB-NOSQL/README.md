# Amazon DynamoDB — NoSQL Data Modelling and Operations

## 1. Learning objectives
Design partition/sort keys from access patterns, use Query and indexes, choose capacity mode, understand consistency, Streams, TTL, transactions, backups, IAM and operational troubleshooting.

Prerequisites: JSON, basic data modelling and AWS IAM.

## 2. What DynamoDB is
DynamoDB is a managed key-value and document database. It stores items in tables and provides managed scaling and availability. Its design is different from relational SQL: begin with the application's read/write patterns, then choose keys and indexes that serve those patterns efficiently.

## 3. Analogy and limits
Imagine a warehouse where every parcel has a routing label. The partition key routes you to a group and the sort key orders related parcels. This helps explain key access, but actual partition distribution, capacity and consistency are managed by DynamoDB internals.

## 4. Strengths and trade-offs
Strengths: managed operation, predictable key-based access, flexible attributes, streams and scaling. Trade-offs: joins are not native, access patterns need deliberate design, secondary indexes add cost/complexity, and scans are inefficient for frequent application paths.

## 5. Data model
- Table: collection of items.
- Item: record; attributes may differ between items.
- Partition key: required primary key attribute.
- Sort key: optional second key; items sharing a partition key are ordered by sort key.
- Composite key: partition + sort key.
- Query: retrieve by partition key and optional sort-key condition.
- Scan: examine table/index items; filter expressions are applied after reading and do not make a scan equivalent to a keyed query.
- GSI: alternate key schema, separately maintained and eventually consistent reads.
- LSI: same partition key as table with alternate sort key; must be created with the table.
- Conditional write: update only if a condition is true.
- Transactions: grouped ACID operations within service limits.
- TTL: expiration timestamp attribute; deletion is asynchronous.
- Streams: ordered item-level change records per shard for consumers.
- DAX: in-memory cache for supported read-heavy workloads.

## 6. Single-table design example
For a simple marketplace, use PK and SK:
- PK USER#123 / SK PROFILE
- PK USER#123 / SK BOOKING#2026-12-01#A001
- PK SPACE#456 / SK LISTING
- PK SPACE#456 / SK BOOKING#2026-12-01#A001

This allows retrieving a user profile and related bookings by one partition key. A GSI might support querying bookings by status/date. Do not copy this model blindly: validate every required access pattern, item collection size, uniqueness and hot-key risk.

## 7. Request lifecycle and consistency
A request is authenticated and authorised, routed using key values, then served by the service. Eventually consistent reads are the default for many read paths; strongly consistent reads are supported for tables and LSIs but not GSIs or Streams. Global tables replicate across Regions with their own consistency/conflict semantics; understand the selected mode before designing writes.

## 8. Capacity modes
- On-demand: pay per request; suitable for variable/unpredictable workloads, subject to scaling behaviour and quotas.
- Provisioned: configure read/write capacity units and optionally autoscale.
- Capacity units depend on item size and consistency/operation type; calculate with current documentation and load tests.
Avoid choosing based on a guessed request count alone.

## 9. Integrations
IAM, Lambda, API Gateway, EventBridge, Streams, Kinesis, SQS, CloudWatch, KMS, Backup and global tables are common integrations.

## 10. Console lab
Create table LabOrders with PK (String) and SK (String). Insert order items using CUSTOMER#id as PK and ORDER#timestamp as SK. Use Explore items to query one customer's orders. Create a GSI only for a real alternate query pattern. Enable point-in-time recovery and inspect table metrics. Delete the table after the lab if no longer needed.

## 11. CLI examples
    aws dynamodb create-table --table-name LabOrders --attribute-definitions AttributeName=PK,AttributeType=S AttributeName=SK,AttributeType=S --key-schema AttributeName=PK,KeyType=HASH AttributeName=SK,KeyType=RANGE --billing-mode PAY_PER_REQUEST --region ap-south-1
    aws dynamodb put-item --table-name LabOrders --item '{"PK":{"S":"CUSTOMER#42"},"SK":{"S":"ORDER#1001"},"total":{"N":"499.00"}}' --region ap-south-1
    aws dynamodb query --table-name LabOrders --key-condition-expression "PK = :pk" --expression-attribute-values '{":pk":{"S":"CUSTOMER#42"}}' --region ap-south-1
    aws dynamodb describe-table --table-name LabOrders --region ap-south-1

Use exact key attribute types. Do not run create-table repeatedly against an existing table.

## 12. Python SDK example
    import boto3
    from boto3.dynamodb.conditions import Key

    table = boto3.resource("dynamodb").Table("LabOrders")
    result = table.query(
        KeyConditionExpression=Key("PK").eq("CUSTOMER#42")
    )
    for item in result["Items"]:
        print(item)

Paginate LastEvaluatedKey for results beyond one response. SDK uses role/profile credentials; never hardcode keys.

## 13. Terraform example
    resource "aws_dynamodb_table" "orders" {
      name         = "lab-orders"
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
      point_in_time_recovery {
        enabled = true
      }
      server_side_encryption {
        enabled = true
      }
    }

Add GSI definitions only after modelling access patterns. Use deletion protection for important production tables and review Terraform destroy plans carefully.

## 14. Project: order management
Create an API that writes orders with conditional expressions to prevent duplicate order IDs. Query customer orders by PK/SK, add a GSI for a required operational lookup, and publish changes through Streams to a Lambda consumer. Make consumers idempotent and monitor iterator age and throttling.

## 15. Security
Use IAM roles and least-privilege table/index ARNs; restrict tenant access using carefully designed IAM conditions where supported. Encrypt data at rest, use TLS, protect backups and avoid putting sensitive data in keys. Use resource policies and VPC endpoints where they improve network controls.

## 16. Monitoring
Watch ConsumedRead/WriteCapacityUnits, ThrottledRequests, Read/WriteThrottleEvents, SuccessfulRequestLatency, SystemErrors, ConditionalCheckFailedRequests, OnlineIndexPercentageProgress and Stream IteratorAgeMilliseconds. Enable Contributor Insights where useful to identify hot keys.

## 17. Troubleshooting
1. ProvisionedThroughputExceeded: inspect capacity, hot keys, retries and backoff.
2. Hot partition: distribute partition-key traffic; avoid timestamp-only or constant keys.
3. Query returns incomplete results: paginate with LastEvaluatedKey.
4. ValidationException: key names/types or expression syntax mismatch.
5. ConditionalCheckFailed: condition is false; handle as expected concurrency outcome.
6. GSI query lacks latest write: GSI reads are eventually consistent.
7. Stream consumer lag: increase processing capacity, reduce batch failures and inspect poison records.
8. Cost unexpectedly high: review scans, item size, index projection, backups, Streams and request patterns.

## 18. Backup and recovery
Enable PITR for continuous recovery and use on-demand backups for retained restore points. Restoring creates a new table; update application configuration and validate indexes, streams, IAM and alarms. Global tables are for multi-Region operation, not a replacement for independent backup/retention.

## 19. Cost and performance
Cost depends on read/write request units or provisioned capacity, item sizes, GSIs, Streams, backups, restore, data transfer and optional features. Project item growth, use compact attributes, choose index projections deliberately and prefer Query to Scan for application traffic.

## 20. Interview Q&A
**Q1. What is a partition key?** The key used to distribute and locate items.
**Q2. What is a sort key?** An optional key that orders items sharing a partition key.
**Q3. Query vs Scan?** Query uses a partition key; Scan examines a broader table/index range.
**Q4. GSI vs LSI?** GSI can use a different partition key and is maintained separately; LSI shares the table partition key and has creation-time constraints.
**Q5. Are GSI reads strongly consistent?** No, GSI reads are eventually consistent.
**Q6. What is a hot key?** A key receiving disproportionate traffic and causing uneven load/throttling.
**Q7. What does TTL do?** Asynchronously deletes items after an expiration timestamp.
**Q8. Why use conditional writes?** To enforce business invariants and avoid lost updates/duplicates.

## 21. Exercises
Build a table and query by composite key; implement conditional order creation; add a GSI for one alternate access pattern; enable PITR; consume Streams with Lambda; test duplicate event processing and pagination.

## 22. Production checklist and glossary
Checklist: access patterns documented; key distribution tested; indexes justified; capacity mode selected; retry/idempotency; PITR; least privilege; alarms; pagination; load test; cost forecast.
Glossary: PK = partition key; SK = sort key; GSI = global secondary index; LSI = local secondary index; TTL = time to live; PITR = point-in-time recovery.

Official docs: [DynamoDB Developer Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/), [DynamoDB API](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/), [Pricing](https://aws.amazon.com/dynamodb/pricing/).