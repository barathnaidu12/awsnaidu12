# AWS Cost Management and FinOps — Budgets, Cost Explorer, CUR and Optimization

## 1. Learning objectives
Build cost visibility, allocate spend to owners, forecast usage, detect anomalies, optimise compute/storage/network/database costs and establish a recurring FinOps operating model. Prerequisites: AWS accounts, tagging, billing concepts and basic architecture.

## 2. FinOps principles
Cloud cost is an engineering and business signal. Optimisation is continuous: inform teams, measure unit economics, optimise architecture and verify that savings persist without harming reliability/security. Balance cost against performance, availability, compliance and operational effort. Do not optimise a critical service based only on a monthly bill.

## 3. Billing and cost vocabulary
- **Unblended cost:** usage cost before some allocation adjustments.
- **Amortized cost:** spreads upfront/reservation fees across the relevant period.
- **Net cost:** reflects applicable discounts/credits according to the selected billing view.
- **Usage type/operation:** detail that helps identify the billed activity.
- **Cost allocation tag:** tag enabled for billing reports to group spend.
- **Savings Plans/Reserved Instances:** commitment-based pricing options with eligibility and utilisation considerations.
- **Data transfer:** network charges that can arise across AZs, Regions, internet and services.
Billing views, discount treatment and terminology may vary by account and billing configuration. Confirm the selected metric before comparing periods.

## 4. Cost visibility architecture
    AWS accounts / OUs
          |
    Billing and Cost Management
      ├── Cost Explorer / forecasts
      ├── Budgets / notifications
      ├── Cost Anomaly Detection
      └── Cost and Usage Report (CUR)
                 |
       allocation tags / account mapping
                 |
       owner dashboards / FinOps review
                 |
       engineering action → measured savings
Use a dedicated payer/management billing view where applicable and delegate analysis to appropriate roles. Billing data is sensitive business information; apply least-privilege access.

## 5. Establish a baseline
1. Identify all accounts, Regions, environments and business owners.
2. Enable cost allocation tags for agreed keys such as Application, Environment, Owner and CostCentre.
3. Review untagged spend and shared-service allocation.
4. Compare at least several billing periods and separate one-time migration/spike costs.
5. Group by service, linked account, Region, usage type, operation and tag.
6. Define a unit metric: cost per request, tenant, GB stored, build, training hour or transaction.
7. Record service-level and reliability constraints before changing architecture.

Tags are not automatically retroactive in all billing views and may need activation. Enforce tag standards with IaC/policy and reconcile resources that cannot be tagged.

## 6. Cost Explorer
Use Cost Explorer to group/filter costs, compare time ranges, inspect daily/monthly trends and create forecasts. Start broad (service/account), then drill into usage type and operation. Use the correct cost metric (unblended, amortized or net amortized) for the question. Forecasts are estimates based on history, not guarantees; unusual launches, discounts and seasonality can change results.

CLI/API access depends on billing permissions and account configuration. Do not assume the standard regional AWS CLI endpoint pattern applies to every billing API.

## 7. AWS Budgets
Create monthly cost budgets for total account, service, linked account or tag dimensions. Add actual and forecast thresholds and route notifications to responsible recipients. A budget is an alerting mechanism; it does not automatically stop resources unless you explicitly configure a supported action. Budget actions can restrict permissions or apply policies and must be tested carefully to avoid production outage.

A useful baseline:
- Account monthly budget at 50%, 80%, 100% actual.
- Forecast threshold at 100%.
- Separate sandbox and production budgets.
- Service-specific budgets for high-variance workloads.
- Owner notifications and escalation path.
Avoid alert fatigue: each budget needs an owner and response playbook.

## 8. Cost Anomaly Detection
Configure monitors for the payer/account, service or cost allocation dimension where appropriate. Set alert subscriptions and thresholds. Investigate the first unusual date, affected service/account/Region, usage type, resource ID (where available), deployment/change history and traffic pattern. Distinguish genuine anomaly from expected workload growth, delayed billing, new discounts or data corrections.

## 9. Cost and Usage Report (CUR)
CUR provides detailed billing and usage data suitable for analysis in S3 and tools such as Athena/QuickSight. Plan report granularity, refresh, data integration, retention, partitioning and permissions. CUR schemas and table formats evolve; use the current Billing documentation and generated table definitions rather than hard-coding assumed columns. Protect billing exports because they reveal account and business usage patterns.

## 10. High-impact optimisation areas
**EC2:** right-size from CPU, memory, network and disk telemetry; use Auto Scaling; stop idle dev systems; evaluate Graviton compatibility; use Spot only for interruption-tolerant workloads; compare commitment coverage with stable baseline demand.

**EBS:** remove unattached/obsolete volumes only after owner and snapshot checks; right-size volume type/size/IOPS; use lifecycle and backup policies; avoid overprovisioning provisioned performance.

**S3:** apply lifecycle transitions based on access patterns; expire incomplete multipart uploads; remove obsolete versions only with retention approval; choose storage class with retrieval/early-delete charges understood; compress and partition analytics data.

**RDS:** right-size instance/storage; review idle databases and replicas; tune queries/indexes; use appropriate deployment options; consider reserved capacity for stable workloads; do not trade away required HA or backup.

**ECS/EKS:** right-size requests/limits and task resources; scale to demand; reduce idle node pools; use Spot for fault-tolerant capacity; inspect overprovisioned clusters and unused load balancers.

**Lambda/API:** optimise duration/memory with measurements; reduce retries/payload size; control provisioned concurrency; avoid excessive log retention and noisy invocation patterns.

**Networking:** inspect NAT Gateway bytes/hours, cross-AZ traffic, inter-Region transfer, public IPv4 charges and unnecessary load balancers; use endpoints where cost-effective after considering endpoint hourly/data processing costs.

**Observability:** right-size log ingestion/retention, custom metric cardinality, traces/sampling and data-event selectors without losing incident evidence.

## 11. Savings Plans and Reserved Instances
Commitments can reduce eligible compute/database costs in exchange for usage/term commitments. Analyse historical stable demand, coverage, utilisation, flexibility, Region/service eligibility, payment option and risk of future changes. Do not buy commitments to cover temporary spikes. Review coverage and utilisation monthly; unused commitments are still a cost.

## 12. Architecture decisions and unit economics
Evaluate cost per successful transaction/request, per active user, per GB-month, per training hour or per tenant. Compare architecture alternatives using the same workload and reliability target. Include hidden costs: NAT, inter-AZ/Region transfer, load balancers, support, observability, backup, security, idle capacity and operational time. Measure before/after with a representative period and workload.

## 13. Console lab
1. Open Billing and Cost Management and review Cost Explorer.
2. Group the last few months by service and linked account.
3. Drill into a high-cost service by usage type and Region.
4. Create a sandbox monthly budget with actual and forecast alerts.
5. Create a Cost Anomaly Detection monitor and subscription.
6. Enable agreed cost allocation tags and review unallocated spend after activation.
7. Inspect CUR setup options and plan an S3/Athena analysis without exposing billing data publicly.
8. Record a baseline, optimisation hypothesis, expected impact and rollback condition.

## 14. CLI and API discovery
    aws ce get-cost-and-usage --time-period Start=2026-11-01,End=2026-12-01 --granularity MONTHLY --metrics UnblendedCost --group-by Type=DIMENSION,Key=SERVICE
    aws budgets describe-budgets --account-id ACCOUNT_ID
    aws ce get-cost-forecast --time-period Start=2026-12-01,End=2027-01-01 --metric UNBLENDED_COST --granularity MONTHLY
Use dates in the billing period and permissions appropriate to the billing account. End date is exclusive for Cost Explorer time ranges. Replace sample dates with the period being analysed.

## 15. Governance and automation
Define cost owners and escalation levels. Use tagging policies, IaC defaults, budget alerts and anomaly subscriptions. Route notifications to ticketing/chat through approved integrations. Automated stop/scale actions should be restricted to explicitly opted-in non-production resources, have exclusions, owner notification, audit trail and recovery path. Never automatically terminate stateful production resources based solely on a budget threshold.

## 16. Troubleshooting
- **Cost Explorer empty/denied:** check billing access, payer/member-account visibility, date range, Region-independent billing permissions and data refresh.
- **Tags missing:** verify tag key/value on resource, billing tag activation and time since activation; tags may not apply retroactively.
- **Budget alert not received:** check threshold type, notification subscriber confirmation, SNS/email delivery and budget update delay.
- **Unexpected NAT spend:** inspect processed bytes, AZ routing, image pulls, package downloads and endpoint options.
- **EC2 cost remains after stop:** inspect EBS, snapshots, Elastic IP/public IPv4, load balancers and other attached resources.
- **Savings Plan underutilised:** compare commitment schedule with actual eligible usage and account/Region/service scope.
- **CUR query fails:** inspect delivery status, S3 permissions, table crawler/schema, partitions and Athena workgroup.
- **Anomaly not detected:** inspect monitor scope, threshold, data delay and subscription.
- **Bill differs from estimate:** compare cost metric, credits/discounts, taxes, data transfer, support and billing adjustments.

## 17. Interview questions and answers
**Q1. Cost Explorer vs CUR?** Cost Explorer is interactive cost analysis; CUR provides detailed billing/usage records for deeper analytics.

**Q2. Budget vs anomaly detection?** A budget compares spend/forecast with configured thresholds; anomaly detection flags unusual patterns against expected behaviour.

**Q3. Why use amortized cost?** It allocates eligible upfront/commitment costs across the usage period to better compare underlying consumption.

**Q4. What is unit economics?** Cost expressed against a business unit such as request, transaction, tenant or training hour.

**Q5. When should you buy Savings Plans?** When stable eligible baseline demand and commitment risk have been analysed.

**Q6. Why can NAT Gateway be expensive?** It has hourly and data processing charges, with possible additional transfer charges.

**Q7. Does a budget stop resources?** No, not by default; it alerts. Supported budget actions require explicit configuration and safeguards.

**Q8. Why is cost optimisation not just downsizing?** It must preserve SLOs, resilience, security and operational requirements.

## 18. Hands-on exercises and production checklist
Exercises: create monthly budgets; identify top three cost drivers; build CUR query; calculate cost per 1,000 requests; right-size a dev EC2 instance from metrics; compare NAT vs endpoints; inspect EBS unattached volume inventory; prepare a commitment recommendation with coverage/utilisation assumptions.

Checklist: owner tags; billing access governance; budgets; anomaly monitor; CUR retention; unit metrics; shared-cost allocation; commitment review; idle-resource review; network cost review; before/after evidence; SLO guardrails; no unsafe auto-termination.

## 19. Glossary and official references
- CUR: Cost and Usage Report; FinOps: financial operations; RI: Reserved Instance; SP: Savings Plan; TCO: total cost of ownership.
- [AWS Billing and Cost Management](https://docs.aws.amazon.com/cost-management/latest/userguide/what-is-costmanagement.html)
- [Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)
- [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- [Cost Anomaly Detection](https://docs.aws.amazon.com/cost-management/latest/userguide/manage-ad.html)
- [Cost and Usage Reports](https://docs.aws.amazon.com/cur/latest/userguide/what-is-cur.html)
- [AWS Pricing Calculator](https://calculator.aws/)
