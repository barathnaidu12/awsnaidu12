# SQS, SNS and EventBridge

## Why event-driven architecture
Queues and event buses decouple producers from consumers and allow independent scaling. They also introduce eventual consistency, retries, duplicate delivery and ordering considerations.

## Service comparison
- SQS: durable message queue. Standard queues provide at-least-once delivery and best-effort ordering; FIFO queues support ordering and deduplication within documented limits.
- SNS: pub/sub fan-out to subscribers such as SQS, Lambda, HTTPS and email.
- EventBridge: event bus and rules route events between AWS services, SaaS partners and custom applications.

## Patterns
- Work queue: API writes a job to SQS; workers poll and process.
- Fan-out: SNS sends a copy to multiple SQS queues.
- Event routing: producers publish domain events; EventBridge rules route selected events.
- Failure isolation: configure dead-letter queues (DLQs), redrive policies and alarms.

## Console lab
1. Create an SQS queue with visibility timeout longer than normal processing time.
2. Configure retention, encryption, long polling and a DLQ.
3. Send and receive a test message; delete only after successful processing.
4. Create an SNS topic and subscribe an SQS queue; configure the queue resource policy.
5. Publish a test event and verify delivery.
6. Create an EventBridge rule matching a sample event and route it to a test target.

## CLI
~~~bash
aws sqs list-queues
aws sqs get-queue-attributes --queue-url "$QUEUE_URL" --attribute-names All
aws sqs send-message --queue-url "$QUEUE_URL" --message-body '{"type":"demo"}'
aws sns list-topics
aws events list-rules --event-bus-name default
~~~

Terraform starter:
~~~hcl
resource "aws_sqs_queue" "dead_letter" {
  name                    = "jobs-dlq"
  message_retention_seconds = 1209600
  sqs_managed_sse_enabled = true
}

resource "aws_sqs_queue" "jobs" {
  name                       = "jobs"
  visibility_timeout_seconds = 120
  receive_wait_time_seconds  = 20
  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.dead_letter.arn
    maxReceiveCount     = 5
  })
}
~~~

## Reliability, security and monitoring
Design idempotent consumers because duplicate delivery can occur. Set visibility timeout and retries deliberately; use DLQs and alarms. Encrypt messages and restrict send/receive permissions. Monitor queue depth, age of oldest message, DLQ depth, SNS delivery failures and EventBridge failed invocations.

## Troubleshooting and interview prep
Check IAM and resource policies, KMS permissions, visibility timeout, retention, subscription confirmation, SNS-to-SQS policy, event pattern matching and target permissions. Explain queue vs pub/sub vs event bus, standard vs FIFO, long polling, DLQ, idempotency and retry/backoff.
