# Amazon DynamoDB

## Purpose
DynamoDB is a managed NoSQL key-value/document database. Data modelling starts with access patterns; partition and sort keys determine how items are grouped and queried.

## Concepts
Tables, items, attributes, partition key, sort key, secondary indexes, capacity modes, TTL, streams, transactions, point-in-time recovery and conditional writes.

## Console lab
1. Create a table with a partition key such as `customerId` and sort key `createdAt`.
2. Choose on-demand capacity for a small exploratory lab.
3. Enable point-in-time recovery if the lab requires recovery practice.
4. Add sample items and query by partition key.
5. Create a GSI only to support a defined access pattern.
6. Test conditional writes and TTL in a disposable table.
7. Delete the table when finished.

## CLI
```bash
aws dynamodb list-tables
aws dynamodb describe-table --table-name YOUR_TABLE
aws dynamodb scan --table-name YOUR_TABLE --max-items 5
```
A scan reads broadly and is not the default application query pattern. Prefer Query with a key condition.

## Design and operations
Choose partition keys to distribute traffic, avoid hot partitions, model indexes deliberately and understand consistency options. Monitor throttled requests, consumed capacity, latency and system errors. Use alarms and retry with exponential backoff and jitter.

## Security
Use IAM fine-grained access where appropriate, encryption, VPC endpoints for private connectivity, point-in-time recovery and data classification. Avoid exposing broad Scan permissions without need.

## Interview
Partition vs sort key; Query vs Scan; GSI vs LSI; eventual vs strong consistency; on-demand vs provisioned; hot partition; TTL; DynamoDB Streams.

Docs: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html
