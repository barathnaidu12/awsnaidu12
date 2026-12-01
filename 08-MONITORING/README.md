# AWS Observability — CloudWatch, CloudTrail, X-Ray and Operational Response

## 1. Learning objectives
Understand metrics, logs and traces; instrument workloads; build dashboards and actionable alarms; audit AWS API activity; correlate incidents; and design a practical monitoring baseline. Prerequisites: EC2, IAM, Linux, networking and basic application operations.

## 2. What observability means
Monitoring tells you whether known conditions are healthy. Observability helps explain unfamiliar behaviour from emitted telemetry. A useful operational model combines:
- Metrics: numeric time series such as request rate, latency, CPU and queue depth.
- Logs: timestamped event records with context and severity.
- Traces: a request's path through services and dependencies.
- Events: discrete state changes such as deployments, scaling and alarms.
Do not monitor only CPU. Include availability, latency, traffic, errors, saturation, queue age, database connections, throttles and business outcomes.

## 3. AWS service responsibilities
**Amazon CloudWatch** collects metrics and logs, supports alarms, dashboards, Logs Insights, metric filters and event-related capabilities. **AWS CloudTrail** records AWS API activity for governance, audit and investigation. **AWS X-Ray** provides distributed tracing for instrumented applications. **EventBridge** routes events to targets and is useful for event-driven operational automation. These services complement each other rather than replace each other.

## 4. Observability architecture
    Application / AWS resource
       ├── Metrics ──> CloudWatch Metrics ──> Alarm
       ├── Logs ─────> CloudWatch Logs ─────> Insights / metric filter
       ├── Traces ───> X-Ray / supported tracing backend
       └── Events ──> EventBridge / CloudTrail
                                  |
                         SNS / incident system
                                  |
                    On-call → investigate → remediate
Correlate telemetry using request IDs, trace IDs, resource identifiers, deployment versions and timestamps. Keep clocks synchronised.

## 5. CloudWatch metrics fundamentals
A metric is identified by namespace, metric name and dimensions. A dimension set creates a distinct time series. Period defines aggregation interval; statistic defines how samples are summarised (Average, Sum, Minimum, Maximum or SampleCount). Understand units, resolution, retention and missing-data behaviour. High-cardinality dimensions can create large metric volume and cost.

AWS service metrics are often published automatically. OS-level memory and filesystem metrics are not generally available from EC2 basic monitoring; install and configure the CloudWatch Agent or publish custom metrics. Confirm the agent's IAM permissions, configuration and network path.

## 6. CloudWatch Logs
A log group contains log streams; streams commonly represent an instance, container or process. Define retention rather than keeping all logs indefinitely. Use structured JSON with timestamp, severity, service, environment, request ID and trace ID. Avoid credentials, tokens, passwords and unnecessary personal data. Apply encryption/access controls and consider subscription filters for centralised analysis.

Useful Logs Insights example:
    fields @timestamp, @message
    | filter @message like /ERROR/
    | sort @timestamp desc
    | limit 50
Adapt the query to the actual log format. Start with a narrow time range and inspect sample events before broad queries.

## 7. Alarms and notifications
An alarm evaluates a metric using a threshold, comparison operator, period, evaluation periods and datapoints-to-alarm. Choose missing-data treatment deliberately: breaching, notBreaching, ignore or missing depending on signal semantics. Configure actions for ALARM/OK/INSUFFICIENT_DATA only when each transition is useful. Route notifications to a monitored SNS subscription or incident system and test delivery.

Prefer symptoms and SLOs over noisy low-level alerts. A useful alert has a clear owner, severity, runbook and action. Avoid creating alarms that nobody can respond to.

## 8. Dashboards and SLOs
Create dashboards around operational questions:
- Is the user-facing service available?
- Is p95/p99 latency within target?
- Are error rates or throttles increasing?
- Is capacity saturated?
- Which dependency or deployment changed?
Define service-level indicators (SLIs), service-level objectives (SLOs) and error budgets. Keep dashboards focused; include links to logs, traces and deployment history.

## 9. Console hands-on lab
1. Open CloudWatch in the same Region as the test workload.
2. Inspect EC2, Lambda or ALB metrics and note namespace/dimensions.
3. Create a dashboard with availability, request count, latency and error metrics.
4. Create a test alarm with a meaningful threshold and notification action.
5. Create a log group, set retention and send a harmless test log event.
6. Use Logs Insights to find ERROR records.
7. Create a metric filter for a known test pattern and publish a custom metric.
8. Open CloudTrail Event history and locate a test API action.
9. Delete disposable alarms/dashboards/log groups only after retaining evidence needed for learning.

## 10. CLI examples
    aws cloudwatch list-metrics --namespace AWS/EC2 --region ap-south-1
    aws cloudwatch describe-alarms --region ap-south-1
    aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name CPUUtilization --dimensions Name=InstanceId,Value=i-REPLACE --start-time 2026-11-30T00:00:00Z --end-time 2026-11-30T01:00:00Z --period 300 --statistics Average --region ap-south-1
    aws logs describe-log-groups --region ap-south-1
    aws cloudtrail lookup-events --max-results 20 --region ap-south-1
Replace timestamps, IDs and Region with real values. Metric names/dimensions must match the published series. Use paginators for large result sets.

## 11. CloudTrail audit design
Event history provides recent management-event lookup. Trails can deliver events to S3 and optionally CloudWatch Logs; organisation trails support centralised multi-account collection. Understand management events vs data events, read/write selectors, event selectors, advanced selectors, log file validation, encryption and retention. S3 object-level data events can produce substantial volume/cost; enable them based on risk and audit requirements. Protect the log archive account and bucket from workload administrators.

## 12. X-Ray and distributed tracing
A trace represents a request; segments and subsegments capture work performed by services and dependencies. Propagate trace context across HTTP calls and instrument supported SDKs/frameworks. Sampling controls volume and cost. Use traces to locate latency across API Gateway, Lambda, databases and downstream services. A trace is not a complete substitute for metrics or logs; correlate trace IDs with structured logs.

AWS has been evolving its tracing and telemetry ecosystem; check current X-Ray/OpenTelemetry support and service-specific instrumentation guidance before choosing an implementation.

## 13. Application instrumentation pattern
Emit structured logs to stdout/stderr in containers or to a managed log destination. Include a request/correlation ID, operation name, duration, status and safe dependency metadata. Record latency histograms and error counters. Avoid unbounded labels such as raw user IDs in metric dimensions. Instrument inbound requests and outbound dependency calls, and ensure trace context is propagated.

## 14. Security and governance
Use least-privilege permissions for publishing telemetry and reading logs. Separate log writers from log readers and administrators. Encrypt log destinations, protect S3 audit buckets, restrict deletion, define retention and audit changes with CloudTrail. Mask secrets and sensitive payloads before logs leave the application. Consider cross-account observability for central operations with explicit trust and access boundaries.

## 15. Terraform examples
    resource "aws_cloudwatch_log_group" "app" {
      name              = "/app/example"
      retention_in_days = 30
    }

    resource "aws_cloudwatch_metric_alarm" "high_cpu" {
      alarm_name          = "example-high-cpu"
      namespace           = "AWS/EC2"
      metric_name         = "CPUUtilization"
      statistic           = "Average"
      period              = 300
      evaluation_periods  = 3
      threshold           = 80
      comparison_operator = "GreaterThanThreshold"
      dimensions = {
        InstanceId = var.instance_id
      }
    }
A production alarm should include actions, tags, missing-data treatment and a threshold based on workload behaviour. Protect Terraform state and avoid embedding notification secrets.

## 16. Troubleshooting
- **Metric missing:** check namespace, exact dimensions, Region, publishing interval and whether an agent/custom publisher is required.
- **Alarm stuck INSUFFICIENT_DATA:** inspect metric publishing, dimensions, period and missing-data treatment.
- **Alarm does not fire:** verify statistic, threshold, evaluation periods, datapoints-to-alarm and alarm history.
- **EC2 memory metric absent:** verify CloudWatch Agent service, config, instance role and endpoint connectivity.
- **Logs not arriving:** check agent/driver, IAM permissions, log group/stream, DNS, endpoints and timestamps.
- **Logs Insights returns no rows:** widen time range, inspect raw events, validate field names and query syntax.
- **SNS notification missing:** confirm topic subscription is confirmed, alarm action is set and subscriber filtering is not suppressing delivery.
- **CloudTrail event missing:** check account/Region, event category, selectors, trail status and delivery delay.
- **Trace incomplete:** verify instrumentation, context propagation, sampling, permissions and supported integration.
- **Costs unexpectedly high:** inspect ingestion, retention, custom metrics, high-cardinality dimensions, queries, data events and trace volume.

## 17. Incident response workflow
Acknowledge alert → validate signal → determine customer impact → correlate deployment/API events/logs/traces → identify failing dependency → mitigate safely → verify recovery → communicate → write post-incident review. Record timeline, scope, root cause, contributing factors, detection gap and corrective actions. Do not silence recurring alarms without an owner and expiry.

## 18. Cost and performance
CloudWatch charges can include metrics, custom metrics, alarms, dashboards, log ingestion/storage/queries and data transfer. CloudTrail data events, X-Ray traces and third-party integrations can add costs. Set log retention, use appropriate sampling, avoid high-cardinality metrics, archive data where suitable and monitor telemetry spend. Do not reduce telemetry so far that incidents become impossible to investigate.

## 19. Interview questions and answers
**Q1. Metrics vs logs vs traces?** Metrics quantify trends, logs explain discrete events and traces follow a request across services.

**Q2. CloudWatch vs CloudTrail?** CloudWatch is operational telemetry; CloudTrail records AWS API activity and actor context.

**Q3. What is a metric dimension?** A key/value attribute that identifies a particular metric time series.

**Q4. Why is memory not visible by default on EC2?** Basic EC2 metrics are hypervisor-level; guest OS metrics require an agent or custom publishing.

**Q5. What is an alarm evaluation period?** The time window over which the alarm evaluates the selected metric statistic.

**Q6. What is an SLO?** A target for an SLI over a defined period, such as 99.9% successful requests.

**Q7. Why use trace sampling?** To control telemetry volume/cost while retaining representative request paths.

**Q8. Management vs data events in CloudTrail?** Management events record control-plane operations; data events record selected resource-level operations such as object access.

## 20. Hands-on exercises and production checklist
Exercises:
- Build an EC2 dashboard for CPU, network, status checks, memory and disk.
- Create an application error metric filter and alarm.
- Query structured logs by request ID and severity.
- Locate a test IAM/API action in CloudTrail.
- Instrument a sample API and follow one request through its dependencies.
- Define an SLI/SLO and alert on error-budget burn.

Production checklist: telemetry owner; service-level dashboard; actionable alarms; runbooks; structured logs; trace correlation; audit trail; protected central log archive; retention; least-privilege access; budget alerts; tested notification delivery.

## 21. Glossary and official references
- SLI: service-level indicator; SLO: service-level objective; SLA: service-level agreement; p95: 95th percentile latency; cardinality: number of unique time series.
- [CloudWatch User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [CloudWatch Logs Insights](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AnalyzingLogData.html)
- [CloudTrail User Guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/)
- [X-Ray Developer Guide](https://docs.aws.amazon.com/xray/latest/devguide/)
- [OpenTelemetry](https://opentelemetry.io/docs/)
