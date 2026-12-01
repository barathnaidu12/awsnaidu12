# Amazon SQS, SNS and EventBridge — Messaging and Event-Driven Architecture

## 1. Learning objectives
Explain queues, pub/sub and event buses; select SQS, SNS or EventBridge; design retries, visibility timeout, dead-letter queues and idempotent consumers; secure and monitor asynchronous workflows.

Prerequisites: JSON, IAM, Lambda and basic distributed-systems concepts.

## 2. Service definitions
**Amazon SQS** is a managed message queue. Producers send messages; consumers retrieve and delete them after processing. It decouples systems and buffers work.
**Amazon SNS** is a managed pub/sub notification service. Publishers send to a topic and SNS fans messages out to subscribers.
**Amazon EventBridge** is an event bus and routing service. Producers publish structured events; rules filter and route matching events to targets.

## 3. Analogy and limitations
SQS is a task inbox, SNS is a broadcast list, and EventBridge is a programmable event switchboard. These analogies do not describe delivery guarantees, ordering, retries, throughput or filtering semantics completely.

## 4. When to use each
Use SQS when a consumer should pull and process buffered work independently. Use SNS when one publication should notify multiple subscribers. Use EventBridge for event filtering/routing, SaaS/AWS service events and loosely coupled event-driven integration. Common patterns combine them: SNS → multiple SQS queues, or EventBridge → SQS/Lambda targets.

## 5. SQS concepts
- Standard queue: high throughput and at-least-once delivery; duplicates and best-effort ordering are possible.
- FIFO queue: ordering within message groups and deduplication features; throughput and configuration constraints apply.
- Visibility timeout: hides a received message while a consumer processes it. If not deleted before timeout, it can become visible again.
- Long polling: waits for messages up to configured wait time and reduces empty receives.
- Retention: how long messages remain before expiry.
- Redrive policy/DLQ: moves repeatedly failing messages to a dead-letter queue after max receives.
- Message size and batch limits: service limits apply; large payloads often belong in S3 with a pointer in the message.
- Visibility extension: consumer may extend timeout for long work.

## 6. SNS concepts
Topics have subscribers such as SQS, Lambda, HTTPS endpoints, email or SMS (availability and protocols vary). Subscription filter policies reduce unnecessary deliveries. Raw message delivery changes envelope format for supported endpoints. Delivery retries and DLQs differ by endpoint type.

## 7. EventBridge concepts
Event bus receives events; event pattern matches fields; rule routes to target; input transformer can reshape payload. Event archive/replay can support selected recovery use cases. Scheduler is for scheduled invocations and is distinct from relying on custom cron logic in an application.

## 8. Architecture
    Order API → SQS queue → Worker Lambda → Database
                    └── redrive → DLQ → investigation/redrive

    Order service → SNS topic → Queue A / Queue B / Lambda subscribers

    AWS service / SaaS / app → EventBridge bus → rules → SQS / Lambda / Step Functions

Prefer one queue per independently scaled consumer when consumers need separate retry/backlog behaviour.

## 9. Delivery, ordering and reliability
Design for duplicate delivery and idempotent processing. A successful receive does not remove an SQS message; delete it only after durable processing. Standard queues are at-least-once and best-effort ordering. FIFO ordering is scoped to message groups. EventBridge and SNS have their own retry policies and delivery semantics; check target-specific limits. Do not describe these services as exactly-once end-to-end.

## 10. Console walkthrough
Create a standard SQS queue named orders-lab and a separate DLQ. Configure a redrive policy with a small max receive count for the lab. Send a JSON message, receive it, inspect visibility timeout, then delete it. Attach a Lambda consumer only after setting its execution role and event source mapping. Test a poison message and verify DLQ movement. Delete lab resources after testing.

## 11. CLI examples
    aws sqs create-queue --queue-name orders-lab --region ap-south-1
    aws sqs get-queue-url --queue-name orders-lab --region ap-south-1
    aws sqs send-message --queue-url QUEUE_URL --message-body '{"orderId":"1001"}' --region ap-south-1
    aws sqs receive-message --queue-url QUEUE_URL --wait-time-seconds 20 --region ap-south-1
    aws sqs get-queue-attributes --queue-url QUEUE_URL --attribute-names All --region ap-south-1

A received message must be deleted using its receipt handle after successful processing. Treat receipt handles as transient values.

## 12. Python producer example
    import boto3, json
    sqs = boto3.client("sqs")
    response = sqs.send_message(
        QueueUrl="QUEUE_URL",
        MessageBody=json.dumps({"orderId": "1001"})
    )
    print(response["MessageId"])

In production, configure retries, timeouts, encryption, queue policy and application-level idempotency.

## 13. Terraform example
    resource "aws_sqs_queue" "dlq" {
      name                      = "orders-lab-dlq"
      message_retention_seconds = 1209600
      sqs_managed_sse_enabled   = true
    }

    resource "aws_sqs_queue" "orders" {
      name                      = "orders-lab"
      visibility_timeout_seconds = 60
      message_retention_seconds  = 345600
      sqs_managed_sse_enabled    = true
      redrive_policy = jsonencode({
        deadLetterTargetArn = aws_sqs_queue.dlq.arn
        maxReceiveCount     = 5
      })
    }

For SNS/EventBridge add explicit topic/bus policies, subscriptions/rules, target permissions and retry/DLQ configuration. Validate Terraform provider version and service limits.

## 14. Project: asynchronous order processing
API validates an order and stores initial state, then publishes an order event to SQS. A worker processes payment/fulfilment steps with idempotency key = order ID and records outcomes. Configure a DLQ, alarms for oldest message age and visible backlog, bounded retries and a manual redrive procedure. Add EventBridge for domain events consumed by independent analytics and notification services.

## 15. Security
Use IAM least privilege for send/receive/delete and event publishing. Encrypt queues/topics with supported server-side encryption; manage KMS key policies if customer-managed keys are used. Restrict resource policies to trusted principals/accounts and enforce TLS where supported. Validate event schemas and avoid putting secrets or sensitive payloads in messages. Protect DLQ access because it may contain personal data.

## 16. Monitoring
SQS: ApproximateNumberOfMessagesVisible/NotVisible, ApproximateAgeOfOldestMessage, NumberOfMessagesSent/Received/Deleted, empty receives and DLQ depth. SNS: published/delivered/failed notifications and subscription delivery failures. EventBridge: matched/failed invocations, throttles, retries, DLQ deliveries and event age. Alert on backlog age, not just queue depth.

## 17. Troubleshooting
1. Messages reappear: consumer did not delete them or visibility timeout expired during processing.
2. Duplicate processing: standard queue redelivery; implement idempotency and deduplication.
3. DLQ grows: inspect poison payload, consumer logs, permissions and downstream outages before redrive.
4. Queue backlog increases: consumer throughput below producer rate; scale consumers and check downstream capacity.
5. Lambda not triggered: inspect event source mapping state, IAM, queue policy, batch size and visibility timeout.
6. SNS subscription not receiving: confirm subscription is confirmed, filter policy and endpoint permissions.
7. EventBridge rule not matching: validate event source, detail-type, pattern fields and bus.
8. Target delivery fails: inspect target resource policy, role, retry policy, throttling and DLQ.

## 18. Recovery
Retain DLQ messages long enough for investigation. Redrive only after fixing the root cause and ensuring handlers are idempotent. Use EventBridge archive/replay where configured and suitable. Define replay rate limits to avoid overwhelming downstream services. Back up application state independently of transient messages.

## 19. Cost and performance
SQS pricing is request-based with payload/batch effects; SNS charges vary by delivery type and volume; EventBridge pricing depends on event ingestion/features/targets. Batching, long polling and filtering can reduce unnecessary requests. Avoid infinite retries and oversized payloads; store large objects in S3 and send references.

## 20. Interview questions
**Q1. SQS vs SNS?** SQS is a queue consumers pull from; SNS is pub/sub fan-out to subscribers.
**Q2. SNS vs EventBridge?** SNS is notification fan-out; EventBridge provides event-bus routing with event patterns and broader event integrations.
**Q3. What is visibility timeout?** The period a received message is hidden while processing.
**Q4. What is a DLQ?** A queue for messages that fail repeated processing.
**Q5. Standard vs FIFO?** Standard prioritises high throughput with at-least-once/best-effort ordering; FIFO provides ordered message groups and deduplication features.
**Q6. Why idempotency?** Delivery may be repeated; side effects must not be duplicated.
**Q7. Why long polling?** Reduces empty receives and cost/latency for waiting consumers.
**Q8. What does EventBridge rule do?** Matches events against a pattern and routes them to configured targets.

## 21. Exercises
Send/receive/delete messages; configure DLQ; deliberately fail a consumer; build SNS fan-out to two queues; create EventBridge rule filtering a custom event; implement idempotency and redrive.

## 22. Production checklist and glossary
Checklist: delivery semantics understood; idempotent consumer; visibility timeout tuned; DLQ and alarm; encryption; resource policy; long polling; backlog-age alarm; replay plan; payload schema/versioning; cost review.
Glossary: DLQ = dead-letter queue; FIFO = first-in first-out; fan-out = one-to-many delivery; event bus = event routing channel; idempotency = repeated request has safe outcome.

Official docs: [SQS Developer Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/), [SNS Developer Guide](https://docs.aws.amazon.com/sns/latest/dg/), [EventBridge User Guide](https://docs.aws.amazon.com/eventbridge/latest/userguide/), [pricing](https://aws.amazon.com/messaging/).