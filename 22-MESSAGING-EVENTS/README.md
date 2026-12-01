# SQS, SNS and EventBridge

## Service roles
- SQS: durable message queue that decouples producers and consumers.
- SNS: pub/sub messaging that fans notifications out to subscribers.
- EventBridge: event bus and rules for routing events between producers and targets.

## Patterns
SNS → multiple SQS queues for fan-out; EventBridge rules → targets for event-driven integration; SQS visibility timeout and dead-letter queue for controlled retries.

## CLI
```bash
aws sqs list-queues
aws sns list-topics
aws events list-event-buses
aws events list-rules --event-bus-name default
```

## Console lab
Create a standard SQS queue and a DLQ, configure a redrive policy, send/receive/delete a test message and observe visibility timeout. Create an SNS topic and subscribe an email endpoint (confirm the subscription). Optionally create an EventBridge rule for a supported sample event. Delete lab resources after testing.

## Reliability
Design consumers to be idempotent. SQS standard queues provide at-least-once delivery; duplicate processing is possible. FIFO queues support ordered processing within message groups with service-specific throughput constraints. Configure retries, visibility timeout, retention, DLQ redrive and alarms.

## Security and monitoring
Use queue/topic resource policies, IAM, encryption and TLS. Monitor queue depth, age of oldest message, DLQ depth, failed invocations and event delivery failures. Avoid placing sensitive data in event payloads without controls.

Interview: queue vs pub/sub vs event bus; visibility timeout; long polling; DLQ; FIFO vs standard; idempotency; EventBridge retry and archive/replay.

Docs: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html, https://docs.aws.amazon.com/sns/latest/dg/welcome.html and https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html
