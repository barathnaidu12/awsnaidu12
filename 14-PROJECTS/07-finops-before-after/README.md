# Project 7 — AWS Cost Optimization with Measured Results

## Outcome
Produce a defensible before/after optimization report using actual billing data, workload metrics and risk review. Do not invent savings percentages.

## Baseline
1. Choose a complete billing period and define scope, account, Region, currency and cost basis (unblended, amortized or net amortized).
2. Enable cost allocation tags and verify tag activation; use Cost Explorer and CUR/Data Exports where appropriate.
3. Group spend by service, account, Region, usage type and tag. Separate one-time credits/refunds and shared costs.
4. Identify idle/underutilized compute, unattached EBS, old snapshots, oversized databases, NAT/data-transfer hotspots, log retention and storage lifecycle opportunities.
5. Record workload SLOs, peak periods, latency, throughput and availability before changing resources.

## Optimization experiments
- Compute: right-size from measured utilization; evaluate Graviton/Spot/Savings Plans only with compatibility and interruption analysis.
- Storage: evaluate gp3 settings, lifecycle tiers, EBS snapshot retention and S3 lifecycle policies.
- Network: inspect NAT Gateway and cross-AZ/Region transfer patterns; consider endpoints only after comparing hourly/data processing costs.
- Databases: review instance sizing, storage, I/O, backup retention and read patterns.
- Observability: right-size log retention and high-cardinality metrics without losing required audit evidence.
- Purchasing: compare On-Demand, Savings Plans and Reserved Instances using stable usage and commitment risk.

## Report format
For each recommendation include baseline monthly cost, expected new monthly cost, one-time migration cost, assumptions, confidence, service/SLO impact, rollback and owner. Calculate realized savings only after a comparable post-change period and normalize for usage/seasonality.

## Evidence and governance
Attach sanitized Cost Explorer/CUR extracts, metric snapshots, change approvals, before/after calculations and rollback outcomes. Protect billing exports and customer/account identifiers. Review AWS pricing pages and calculators for current rates.

## Cleanup
Delete temporary dashboards/exports only when retention permits. Do not delete production resources or reduce resilience solely to meet a target. Cost optimization is constrained by reliability, security and performance.