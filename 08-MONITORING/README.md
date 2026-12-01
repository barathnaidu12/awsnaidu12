# AWS Monitoring and Observability

## Services
CloudWatch provides metrics, logs, alarms, dashboards and events capabilities. CloudTrail records account/API activity. X-Ray supports distributed tracing for instrumented workloads.

## Operational model
Collect metrics/logs/traces → define service-level indicators → create dashboards and actionable alarms → route notifications → investigate → record remediation.

## Console lab
1. Open CloudWatch → Metrics and inspect EC2/Lambda namespaces.
2. Create a dashboard with relevant service metrics.
3. Create an alarm for a meaningful threshold and configure an SNS notification topic.
4. Inspect log groups, retention and metric filters.
5. Review CloudTrail Event history for a recent management event.
6. Delete unused dashboards, alarms, topics and excessive log groups.

## CLI
```bash
aws cloudwatch list-metrics
aws cloudwatch describe-alarms
aws cloudtrail lookup-events --max-results 10
aws logs describe-log-groups
```

## What to monitor
Availability, latency, traffic, errors, saturation, queue depth, throttles, capacity, deployment health and security signals. CPU alone is not enough; include memory, disk and application-level metrics.

## Troubleshooting
Check metric namespace/dimensions, period/statistic, alarm evaluation settings, missing data, log permissions, retention, agent health, time synchronisation and notification delivery.

Interview: metrics vs logs vs traces, alarm states, CloudTrail vs CloudWatch, high-cardinality dimensions and SLI/SLO concepts.

Docs: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html
