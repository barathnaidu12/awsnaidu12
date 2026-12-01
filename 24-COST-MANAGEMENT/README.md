# AWS Cost Management and FinOps

## Core tools
Cost Explorer analyses historical and forecasted spend; AWS Budgets tracks configured thresholds; Cost and Usage Reports (CUR) provide detailed billing data; Compute Optimizer offers resource recommendations; Savings Plans and Reserved Instances provide commitment-based pricing for eligible usage.

## Practical workflow
1. Tag resources consistently (owner, environment, project, expiry).
2. Create budgets and alert notifications.
3. Review Cost Explorer by service, Region, account and tag.
4. Identify idle/oversized compute, unattached volumes, old snapshots, unused IPs, NAT and data-transfer costs.
5. Estimate before deploying; compare on-demand, Spot and commitment options.
6. Validate performance and reliability before rightsizing.
7. Track savings and prevent cost regressions.

## CLI
```bash
aws ce get-cost-and-usage --time-period Start=2026-11-01,End=2026-12-01 --granularity MONTHLY --metrics UnblendedCost
aws budgets describe-budgets --account-id YOUR_ACCOUNT_ID
```
Cost Explorer and Budgets APIs may require specific permissions and can have charges or availability constraints. Replace date/account placeholders and consult current API docs.

## FinOps dimensions
Cost allocation, unit economics, forecasting, anomaly detection, governance, commitment management and engineering optimisation.

## Interview
CapEx vs OpEx; Savings Plans vs Reserved Instances; Spot interruption; CUR; cost allocation tags; data transfer; NAT Gateway cost drivers; budget vs billing alarm.

Docs: https://docs.aws.amazon.com/cost-management/latest/userguide/what-is-costmanagement.html
