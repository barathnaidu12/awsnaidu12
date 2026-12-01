# Amazon API Gateway

## What it does
API Gateway creates and manages APIs that expose backend services. It can provide routing, authentication integration, throttling, request/response transformation, stages, logging and deployment controls.

## Request flow
Client → API endpoint/custom domain → route/resource and method → authorizer/validation → integration (Lambda, HTTP or AWS service) → response mapping → client.

## API styles
- REST API: feature-rich API management options.
- HTTP API: streamlined lower-cost HTTP API feature set.
- WebSocket API: persistent two-way communication.

Choose based on required features, latency, pricing and integration requirements; compare current AWS feature matrix.

## Console lab (HTTP API + Lambda)
1. Create a small Lambda handler and execution role.
2. Open API Gateway → Create API → HTTP API.
3. Add a Lambda integration in the same Region.
4. Create a route such as GET /hello.
5. Create a stage and enable automatic deployment for the learning lab.
6. Invoke the endpoint with curl and inspect Lambda logs.
7. Add an authorizer and throttling appropriate to your use case.
8. Delete the API and Lambda resources after testing.

## CLI discovery
```bash
aws apigatewayv2 get-apis
aws apigatewayv2 get-routes --api-id YOUR_API_ID
aws apigatewayv2 get-stages --api-id YOUR_API_ID
```

## Security and operations
Use IAM, JWT or Lambda authorizers according to client identity needs. Apply throttling, input validation, TLS, access logging, WAF where appropriate, and least-privilege Lambda resource permissions. Avoid logging secrets or full sensitive payloads.

## Troubleshooting
Inspect route/method, stage deployment, integration URI, Lambda invoke permission, authorizer configuration, CORS, payload format version, throttling and backend logs.

Interview: REST vs HTTP API, stages, integrations, authorizers, throttling, CORS, custom domains and Lambda proxy integration.

Docs: https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html
