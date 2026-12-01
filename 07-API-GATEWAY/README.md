# Amazon API Gateway — Detailed Learning Chapter

## Section 1: What is an API?

An Application Programming Interface (API) is a contract that lets two software components communicate. The contract describes the endpoint, method, input, output, authentication and possible errors.

### Restaurant analogy

| Restaurant | Software |
|---|---|
| Customer | Client application |
| Waiter | API |
| Kitchen | Backend service |
| Menu | API contract |
| Order | Request |
| Served food | Response |

The client does not need to know how the backend is implemented. It needs to send a valid request and understand the response.

### Request and response

A request can contain an HTTP method, URL, path/query parameters, headers, identity credentials and a body.

    POST /orders
    Content-Type: application/json

    {"item":"Biryani","quantity":2}

A response contains a status code, headers and optional body.

    201 Created
    {"orderId":"ORD-1001","status":"accepted"}

### HTTP methods

| Method | Purpose | Typical idempotency |
|---|---|---|
| GET | Read a resource | Yes |
| POST | Create/process | Usually no |
| PUT | Replace a resource | Yes |
| PATCH | Partially update | Depends on implementation |
| DELETE | Delete a resource | Yes in intended effect |

Status code families: 2xx success, 3xx redirection, 4xx request/client issue, 5xx server/upstream issue. Common codes: 200, 201, 204, 400, 401, 403, 404, 409, 429, 500, 502, 503 and 504.

## Section 2: What is Amazon API Gateway?

Amazon API Gateway is a managed AWS service for creating, publishing, securing, monitoring and operating APIs. It provides routes/resources, stages, integrations, authorization integrations, throttling, request/response handling, metrics and access logging. Capabilities vary by API type.

It is not a magic security boundary: backend permissions, network reachability, authorization and resource policies still need to be configured correctly.

### Why use it?

- Provide one managed API entry point for web, mobile and partner clients.
- Decouple client contracts from backend implementation.
- Integrate authorization and request validation.
- Apply throttling and quotas where supported.
- Publish stages and controlled API deployments.
- Collect request metrics and access logs.

## Section 3: API types

| Type | Typical use | Key consideration |
|---|---|---|
| REST API | Feature-rich API management | Broad feature set; compare required features and cost |
| HTTP API | Common HTTP workloads | Simpler feature set; often lower overhead |
| WebSocket API | Persistent two-way communication | Connection lifecycle and route selection |

Choose based on authorization, private integration, request mapping, caching, usage plans, protocol requirements, latency, pricing and operational needs. Do not assume every feature exists in every API type.

## Section 4: Architecture and request flow

    Client
      |
      v
    API Gateway endpoint / custom domain
      |
      v
    Route or resource + method
      |
      v
    Authorization, validation and throttling
      |
      v
    Integration: Lambda / HTTP backend / supported AWS service
      |
      v
    Response mapping and status code
      |
      v
    Client

### Lambda integration

Client → API Gateway → Lambda → response. The Lambda function receives request context and returns a structured response. API Gateway must have permission to invoke only the intended function/API.

### HTTP backend integration

Client → API Gateway → HTTP service. The integration target must be reachable. Private integrations require the supported VPC Link and load-balancing/network configuration for the selected API type.

### Asynchronous pattern

Client → API Gateway → Lambda → SQS → worker. Return an acknowledgement quickly and process long-running work asynchronously. Implement idempotency, retry limits and a dead-letter queue.

## Section 5: Create your first API in the AWS Console

Goal: an HTTP API with a GET route integrated with Lambda.

1. Create a Lambda function named hello-api-lab in a sandbox account.
2. Select a currently supported runtime and use the handler below.
3. Open API Gateway → Create API → HTTP API.
4. Add the Lambda function as an integration.
5. Create route GET /hello.
6. Configure a stage; auto-deploy is acceptable for this disposable lab.
7. Confirm the Lambda resource permission is scoped to the API that should invoke it.
8. Deploy and copy the invoke URL.
9. Test the route using curl.
10. Open CloudWatch Logs and inspect the Lambda invocation.
11. Enable API access logs and include request ID, route, status and latency.
12. Delete the API and Lambda when finished.

Python Lambda handler:

    import json

    def lambda_handler(event, context):
        return {
            "statusCode": 200,
            "headers": {"content-type": "application/json"},
            "body": json.dumps({
                "message": "Hello from API Gateway",
                "path": event.get("rawPath", "/")
            })
        }

Expected result: HTTP 200 and a JSON body containing the message and requested path.

## Section 6: Test with curl

    curl -i "$API_URL/hello"

    curl -i -X POST "$API_URL/orders" \
      -H 'content-type: application/json' \
      -d '{"item":"Biryani","quantity":2}'

Use the invoke URL from your own API. Never commit real tokens, authorization headers or private endpoints.

## Section 7: AWS CLI

API Gateway v2 commands manage HTTP and WebSocket APIs. REST APIs use the API Gateway v1 command family.

    aws apigatewayv2 get-apis
    aws apigatewayv2 get-api --api-id "$API_ID"
    aws apigatewayv2 get-routes --api-id "$API_ID"
    aws apigatewayv2 get-integrations --api-id "$API_ID"
    aws apigatewayv2 get-stages --api-id "$API_ID"

    aws apigateway get-rest-apis

These are inspection commands. For create/update commands, export the API definition and use a reviewed deployment workflow. Confirm account and Region before modifying a live API.

## Section 8: Terraform example

This fragment assumes a Lambda function resource already exists.

    resource "aws_apigatewayv2_api" "http" {
      name          = "hello-http-api"
      protocol_type = "HTTP"
    }

    resource "aws_apigatewayv2_integration" "lambda" {
      api_id                 = aws_apigatewayv2_api.http.id
      integration_type       = "AWS_PROXY"
      integration_uri        = aws_lambda_function.hello.invoke_arn
      payload_format_version = "2.0"
    }

    resource "aws_apigatewayv2_route" "hello" {
      api_id    = aws_apigatewayv2_api.http.id
      route_key = "GET /hello"
      target    = "integrations/${aws_apigatewayv2_integration.lambda.id}"
    }

    resource "aws_apigatewayv2_stage" "default" {
      api_id      = aws_apigatewayv2_api.http.id
      name        = "$default"
      auto_deploy = true
    }

Add a scoped Lambda permission allowing API Gateway to invoke the function from this API. For production add authorization, access logs, throttling, custom domain/TLS, alarms, deployment promotion and rollback. Run terraform fmt, validate and plan before apply.

## Section 9: Backend integration patterns

| Backend | Pattern | When to use |
|---|---|---|
| Lambda | API Gateway → Lambda | Serverless request/response |
| ECS behind load balancer | Gateway → supported private integration → load balancer → service | Containerized APIs |
| EC2 HTTP service | Gateway → HTTP integration | Existing application/API |
| SQS | Gateway → integration or Lambda → SQS | Asynchronous work |
| Step Functions | Gateway → workflow integration or Lambda | Multi-step orchestration |

Choose a supported integration for the API type and network design. Do not expose databases directly to clients.

## Section 10: Authentication and security

- IAM authorization suits AWS-signed requests.
- JWT authorizers validate supported token claims for HTTP APIs.
- Lambda authorizers support custom authorization decisions.
- Cognito can integrate user-pool identity flows.
- API keys are for usage identification/plan control in supported patterns; they are not user authentication.
- Apply throttling and request validation.
- Restrict resource policies and private API access where required.
- Protect backend invoke permissions and prevent unintended backend bypass.
- Use TLS and protect custom-domain certificates.
- Never log passwords, bearer tokens or sensitive request bodies.

## Section 11: Monitoring and operations

Enable structured access logs with request ID, route, status, integration latency and response latency. Exclude secrets and sensitive payloads. Monitor request count, 4xx/5xx rates, latency, integration errors and throttling. Correlate API Gateway request IDs with Lambda logs and traces. Create actionable alarms and document service ownership, SLOs and rollback.

## Section 12: Troubleshooting

| Symptom | Likely causes | What to inspect |
|---|---|---|
| 403 | Authorizer, IAM signature, resource policy, API key, WAF | Gateway logs, authorizer result, caller identity |
| 404 | Wrong stage, route, method or custom-domain mapping | Routes, stages and deployment |
| 429 | Throttle or quota exceeded | Usage plan/throttle settings and backend capacity |
| 500 | Gateway configuration or backend error | Execution/access logs and backend logs |
| 502 | Invalid Lambda proxy response or upstream failure | Integration config and function output |
| 504 | Integration/backend timeout | Integration latency and backend dependency timing |
| Browser CORS error | Missing/mismatched preflight or response headers | OPTIONS route, allowed origin/method/header |
| Lambda invoke denied | Missing or over-restricted resource permission | Lambda resource policy and source ARN |

For 429, clients should use exponential backoff with jitter. For long-running operations, return an operation ID and process asynchronously rather than relying on long synchronous timeouts.

## Section 13: Interview questions and answers

**1. API Gateway vs Application Load Balancer?** API Gateway provides API lifecycle and management features; ALB distributes HTTP/HTTPS traffic to targets and provides Layer 7 routing. Choose by required API controls, backend topology, protocol and cost.

**2. REST API vs HTTP API?** REST API offers a broader feature set; HTTP API is a simpler option for common HTTP workloads. Compare exact required capabilities before choosing.

**3. What is a stage?** A named deployment environment/configuration for an API, often used for development, testing and production.

**4. API key vs authorizer?** API key identifies/controls usage in supported plans; an authorizer makes authentication/authorization decisions.

**5. What is Lambda proxy integration?** Gateway forwards request context to Lambda and returns the function's structured response.

**6. How do you secure a private backend?** Use a supported private integration, narrow invoke permissions, backend security groups and no unintended public bypass.

**7. How do you investigate 502?** Inspect gateway integration settings, Lambda response format, function errors and upstream health.

**8. How do you prevent duplicate orders?** Require an idempotency key and persist deduplication/processing state in the backend.

**9. How do you handle throttling?** Use client backoff with jitter, queue-based buffering and capacity-aware gateway limits.

**10. How do you trace latency?** Compare gateway integration latency with total latency, correlate request IDs and inspect backend/dependency telemetry.

## Section 14: Hands-on challenges

1. Create GET and POST routes and verify response codes.
2. Add an authorizer and test both accepted and rejected tokens.
3. Enable structured access logs and create a 5xx alarm.
4. Apply a throttling limit and test controlled traffic.
5. Send an order to SQS for asynchronous processing.
6. Implement idempotency in the order handler.
7. Deploy with Terraform and safely destroy the lab.

## Section 15: Cost and production checklist

Review request volume, caching, data transfer, logging, WAF, custom domain and integration costs in the current pricing page. Avoid logging sensitive data. Use separate environments, least-privilege roles, alarms, tested rollback and API contract/versioning discipline. Validate quotas and Region support before production.

## Official documentation

- https://docs.aws.amazon.com/apigateway/latest/developerguide/
- https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api.html
- https://aws.amazon.com/api-gateway/pricing/
- https://docs.aws.amazon.com/cli/latest/reference/apigatewayv2/
