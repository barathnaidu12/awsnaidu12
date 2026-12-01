# AWS Lambda

## Concept
Lambda runs code in response to events without requiring you to manage servers. You pay according to invocation, duration and configured resources; additional services and networking may add charges.

## Flow
Event source → invocation → execution role permissions → function code → logs/metrics → downstream service. Event source mappings poll supported streams/queues; asynchronous invocation has retry and failure-destination behaviour.

## Console lab
1. Open Lambda → Create function → Author from scratch.
2. Choose a supported runtime and a descriptive function name.
3. Use a dedicated execution role with only required permissions.
4. Add a small handler that returns a simple response.
5. Test with a sample event and inspect CloudWatch Logs.
6. Configure timeout, memory and environment variables carefully.
7. Add a trigger only after understanding its retry and concurrency semantics.
8. Delete the function and associated log groups/roles if no longer needed.

## Python example
```python
import json

def lambda_handler(event, context):
    return {
        "statusCode": 200,
        "headers": {"content-type": "application/json"},
        "body": json.dumps({"message": "hello from Lambda"})
    }
```

## CLI
```bash
aws lambda list-functions
aws lambda get-function --function-name YOUR_FUNCTION
aws logs tail /aws/lambda/YOUR_FUNCTION --follow
```

## Operations
Monitor Invocations, Errors, Duration, Throttles and ConcurrentExecutions. Set alarms on meaningful error rates and latency. Use structured logs, correlation IDs, tracing and reserved concurrency where appropriate.

## Troubleshooting
Check handler name, runtime compatibility, execution-role permissions, timeout, memory, package size, VPC routes/DNS, dependency packaging and event payload shape.

Interview: cold starts, concurrency, execution role, layers, sync vs async invocation, retries, DLQ/destinations and idempotency.

Docs: https://docs.aws.amazon.com/lambda/latest/dg/welcome.html
