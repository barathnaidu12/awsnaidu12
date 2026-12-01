# AWS Lambda — Serverless Compute

## 1. Learning objectives

Understand event-driven compute, invocation models, execution roles, runtimes, concurrency, retries, destinations, networking, observability, deployment and cost. Build and test a small Python function.

Prerequisites: basic Python, JSON, IAM roles, API Gateway and SQS concepts.

## 2. What is Lambda?

AWS Lambda runs your code in response to events without requiring you to provision or manage servers. You upload code or a container image, configure a runtime and resource settings, and invoke it directly or through an event source. AWS manages the underlying compute fleet; you remain responsible for code, permissions, dependencies, scaling behaviour, reliability and downstream capacity.

## 3. Analogy and limitations

Lambda is like a specialist who is called when a task arrives and whose work area is managed for you. You focus on the task rather than maintaining a server. However, Lambda is not an always-running virtual machine: execution is bounded by service limits, startup/runtime characteristics, concurrency quotas and supported invocation patterns.

## 4. Why use it?

Use Lambda for APIs, event processing, automation, scheduled jobs, file processing, lightweight integrations and stream/queue consumers.

Benefits: automatic scaling, pay-per-use model, integrations and no server patching. Trade-offs: execution duration and package limits, cold starts, concurrency management, stateless design, retry/duplicate handling and possible vendor-specific coupling.

## 5. Core concepts

- Function: deployable unit of code plus configuration.
- Runtime: managed language environment such as Python or Node.js; runtime versions have support lifecycles.
- Handler: entry point called by the runtime.
- Execution role: IAM role assumed by Lambda; grants code permission to call AWS services.
- Memory: configured memory also influences available CPU.
- Timeout: maximum execution duration for one invocation.
- Environment variables: configuration, not a safe place for plaintext secrets.
- Version: immutable published snapshot of function code/configuration.
- Alias: named pointer to a version; useful for environments and gradual traffic shifting.
- Concurrency: simultaneous in-flight executions. Reserved concurrency sets an allocation/limit; provisioned concurrency pre-initialises environments for lower startup latency.
- Cold start: setup time when a new execution environment is created.
- Layers: shared libraries/files; container images are another packaging option.
- VPC attachment: allows access to VPC resources through configured networking; it does not automatically give internet access.
- DLQ/destination: routes failed asynchronous events according to invocation configuration.
- Event source mapping: Lambda-managed poller for supported streams and queues.
- Idempotency: safe handling of duplicate event delivery.

## 6. Architecture and invocation models

    API Gateway ── synchronous request/response ──► Lambda ──► DynamoDB
    S3 event ───── asynchronous event ────────────► Lambda ──► SQS
    SQS/Kinesis ── event source mapping poller ───► Lambda ──► downstream

Three important invocation models:
- Synchronous (RequestResponse): caller waits for the function response; caller handles its own retry strategy.
- Asynchronous (Event): Lambda accepts the event and queues it internally; retries and destinations are configured for failure handling.
- Poll-based event source mapping: Lambda polls SQS, Kinesis or DynamoDB Streams and invokes batches. Batch retries, visibility/iterator behaviour and partial batch response configuration matter.

Do not assume all triggers have identical retry semantics.

## 7. Execution lifecycle

1. An event or direct invocation reaches the Lambda service.
2. Lambda selects or creates an execution environment.
3. The runtime initialises and loads the handler/dependencies.
4. The handler receives event and context data.
5. Code uses the execution role's temporary credentials to call permitted services.
6. Logs and metrics are emitted; the environment may be reused but reuse is not guaranteed.
7. On failure, the trigger's invocation model determines retry, redrive or discard behaviour.

Keep persistent state outside the execution environment.

## 8. Design choices

Choose ZIP deployment for straightforward code packages and container images for larger/custom runtime dependencies. Use layers for shared dependencies when they simplify release management. Use provisioned concurrency for latency-sensitive workloads after measuring cold-start impact. Use Step Functions for complex workflows with branching, waits, retries and long-running orchestration rather than chaining many fragile functions.

## 9. Integrations

Common integrations: API Gateway, EventBridge, S3, SQS, SNS, DynamoDB Streams, Kinesis, Cognito, Step Functions, CloudWatch, X-Ray, Secrets Manager, Parameter Store, ECR and VPC endpoints.

## 10. Console walkthrough

1. Open Lambda → Create function → Author from scratch.
2. Choose a supported Python runtime and a unique function name.
3. Create a new execution role with basic Lambda logging permissions.
4. Paste the Python handler shown below and deploy.
5. Use the Test tab to create a JSON event such as {"name":"Barath"}.
6. Inspect response, execution duration, logs and metrics.
7. Add only the permissions required for downstream integrations.
8. Delete the lab function and any log groups or supporting resources you no longer need.

## 11. Python handler and CLI

    import json

    def lambda_handler(event, context):
        name = event.get("name", "world")
        return {
            "statusCode": 200,
            "headers": {"content-type": "application/json"},
            "body": json.dumps({"message": f"Hello, {name}"})
        }

Package and deploy code through the console, SAM, CDK, Terraform or CLI. For a ZIP package:

    zip function.zip lambda_function.py
    aws lambda create-function --function-name hello-lab --runtime python3.12 --role arn:aws:iam::ACCOUNT_ID:role/LAMBDA_EXECUTION_ROLE --handler lambda_function.lambda_handler --zip-file fileb://function.zip
    aws lambda invoke --function-name hello-lab --payload '{"name":"AWS"}' --cli-binary-format raw-in-base64-out response.json
    cat response.json
    aws lambda get-function-configuration --function-name hello-lab

Runtime identifiers and availability change; verify supported runtime versions in the target Region. For updates, use update-function-code and wait for LastUpdateStatus to become Successful.

## 12. SDK invocation example

    import boto3
    import json

    client = boto3.client("lambda")
    result = client.invoke(
        FunctionName="hello-lab",
        InvocationType="RequestResponse",
        Payload=json.dumps({"name": "AWS"}).encode()
    )
    print(result["StatusCode"])
    print(result["Payload"].read().decode())

The calling identity needs lambda:InvokeFunction. The function's execution role is separate from the caller's permission.

## 13. Terraform example

    resource "aws_iam_role" "lambda" {
      name = "hello-lambda-role"
      assume_role_policy = jsonencode({
        Version = "2012-10-17"
        Statement = [{
          Effect = "Allow"
          Principal = { Service = "lambda.amazonaws.com" }
          Action = "sts:AssumeRole"
        }]
      })
    }

    resource "aws_iam_role_policy_attachment" "logs" {
      role       = aws_iam_role.lambda.name
      policy_arn = "arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole"
    }

    resource "aws_lambda_function" "hello" {
      function_name    = "hello-lab"
      role             = aws_iam_role.lambda.arn
      runtime          = "python3.12"
      handler          = "lambda_function.lambda_handler"
      filename         = "function.zip"
      source_code_hash = filebase64sha256("function.zip")
      timeout          = 10
      memory_size      = 256
    }

Pin provider/runtime versions appropriately and manage the ZIP build reproducibly. Add permissions for each integration explicitly.

## 14. End-to-end project: image processing

Create a private S3 upload bucket and configure an object-created notification to SQS. A Lambda event source mapping consumes messages, validates file type/size, creates a thumbnail and writes it to a separate output prefix. Make processing idempotent using object version/ETag or a durable idempotency key. Configure a DLQ, alarms, least-privilege bucket permissions and lifecycle cleanup.

## 15. Security

- Use a dedicated least-privilege execution role per function or trust boundary.
- Scope resource permissions to exact buckets, queues, tables and keys.
- Store secrets in Secrets Manager or Parameter Store and retrieve securely.
- Encrypt environment variables and deployment artefacts where required.
- Validate untrusted event payloads; never trust caller-supplied identity fields.
- Restrict function URLs/API access with IAM or appropriate authorisation.
- Keep dependencies patched and scan packages/container images.
- Use VPC attachment only when required; add endpoints/NAT deliberately.
- Avoid logging tokens, passwords, personal data or full sensitive payloads.

## 16. Monitoring and operations

Monitor Invocations, Errors, Duration, Throttles, ConcurrentExecutions and AsyncEventAge where relevant. Use structured logs, correlation IDs, CloudWatch Logs Insights, alarms and X-Ray tracing. Track downstream throttling and queue age, not only Lambda errors. Set reserved concurrency to protect critical downstream systems when appropriate.

## 17. Troubleshooting

1. **AccessDenied:** inspect execution role trust, attached policies, resource policy, KMS permissions, SCP and permissions boundary.
2. **Task timed out:** measure dependency/network latency, increase timeout only when justified, and use async workflows for long work.
3. **Throttling:** inspect account/function concurrency, reserved concurrency, event source batch size and downstream limits.
4. **No logs:** confirm execution role has log permissions, log group/Region and invocation actually occurred.
5. **VPC function cannot reach internet:** private subnet route to NAT or required VPC endpoints; Lambda VPC attachment alone does not provide internet.
6. **Duplicate processing:** design idempotently and inspect trigger-specific retry behaviour.
7. **Cold-start latency:** reduce package/init work, consider supported runtime options or provisioned concurrency after measuring.
8. **SQS messages repeatedly return:** inspect visibility timeout, batch failure handling, poison messages and DLQ redrive policy.

## 18. Reliability and recovery

Functions are stateless and should tolerate retries. Use DLQs or destinations for asynchronous invocation failures, redrive policies for SQS, partial batch responses for supported event source mappings, and idempotency keys for side effects. Publish versions and use aliases for controlled releases/rollback. Back up the data stores and infrastructure configuration the function depends on.

## 19. Cost and performance

Lambda cost depends on requests, execution duration, configured memory/architecture and additional features; data transfer, logs, NAT, queues and downstream services may add costs. Tune memory using measurements because more memory also provides more CPU. Batch events appropriately, reuse SDK clients outside the handler, reduce package size and avoid unnecessary VPC/NAT traffic. Set log retention rather than retaining every log forever.

## 20. Interview questions and answers

**Q1. What is serverless?** The provider manages the server fleet and scaling infrastructure; the customer still manages code, data, security and configuration.

**Q2. What is a cold start?** Initialisation latency when Lambda creates a new execution environment.

**Q3. Execution role vs invoke permission?** Execution role authorises code to call services; invoke permission authorises a principal/service to invoke the function.

**Q4. What is reserved concurrency?** A guaranteed allocation and maximum concurrency boundary for a function.

**Q5. What is provisioned concurrency?** Pre-initialised execution environments intended to reduce startup latency.

**Q6. Why idempotency?** Events can be delivered more than once; repeated handling must not create duplicate side effects.

**Q7. Lambda vs EC2?** Lambda is event-driven managed execution with bounded invocations; EC2 provides VM-level control and long-running processes.

**Q8. When use Step Functions?** For multi-step orchestration, state, branching, retries, waits and workflow visibility.

## 21. Hands-on exercises

- Deploy the hello function and invoke it using CLI.
- Add an execution role permission to write one object to a specific S3 prefix.
- Trigger a function from SQS and test retry/DLQ behaviour.
- Configure a version and alias, then test rollback.
- Set reserved concurrency and observe throttling.
- Add structured logging, retention and CloudWatch alarms.

## 22. Production checklist and glossary

Checklist: least privilege; supported runtime; dependency scanning; timeout/memory tuned; idempotency; retry/DLQ design; concurrency guardrails; structured logs; alarms; secret management; versioned releases; rollback plan.

Glossary: handler = entry function; execution role = runtime IAM role; concurrency = simultaneous invocations; DLQ = dead-letter queue; ESM = event source mapping; provisioned concurrency = pre-initialised capacity.

Official references: [Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html), [Lambda quotas](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html), [Lambda pricing](https://aws.amazon.com/lambda/pricing/), [Lambda best practices](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html).
