# Project 2 — Serverless Order Processing

## Outcome and architecture
Build an API Gateway → Lambda validation/API → DynamoDB order record → SQS queue → worker Lambda flow. Use a dead-letter queue, idempotency key, structured logs, alarms and least-privilege IAM. Optionally publish business events through EventBridge and customer notifications through SNS.

## Build sequence
1. Define an order schema, state machine (PENDING, PROCESSING, COMPLETED, FAILED) and API contract.
2. Create DynamoDB table with partition key orderId; add only justified indexes, point-in-time recovery and encryption.
3. Create SQS standard queue and DLQ. Set visibility timeout longer than the worker's expected processing time and configure redrive policy.
4. Implement API Lambda validation and persist an order before enqueueing. Return an order ID and asynchronous acceptance response.
5. Implement worker Lambda with partial batch failure reporting where using SQS event-source mappings. Make processing idempotent: duplicate delivery must not charge/process an order twice.
6. Configure API throttling, request validation, authentication/authorization and CORS only for known frontend origins.
7. Grant each Lambda only required table/queue actions and resources. Never put access keys in environment variables.
8. Add log retention, correlation/order IDs, DLQ-depth alarm, Lambda errors/throttles/duration and API 4xx/5xx metrics.
9. Test invalid payloads, duplicate messages, worker timeout, poison message/DLQ redrive and retry behaviour.

## Acceptance evidence
Provide sanitized API request/response, DynamoDB item state transitions, queue/DLQ test, idempotency test, CloudWatch alarm state, IAM policy review and cost estimate. Do not include customer data or secrets.

## Cost and cleanup
API requests, Lambda duration, DynamoDB capacity/storage, SQS requests, logs and data transfer can cost money. Use on-demand capacity for a small learning workload unless a measured workload justifies provisioned capacity. Remove API stages, functions, event mappings, queues, tables, log groups and IAM roles after preserving any desired test evidence.