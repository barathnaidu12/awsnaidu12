# AWS Well-Architected Framework — Architecture Reviews and Design Trade-offs

## 1. Learning objectives
Evaluate workloads systematically against AWS Well-Architected guidance, identify risks, prioritise improvements and document trade-offs. Learn to connect architecture choices to business outcomes, operational evidence and measurable follow-up actions.

## 2. What is the framework?
The AWS Well-Architected Framework provides a consistent way to review workloads and improve design. It is not a certification, automatic compliance guarantee or substitute for threat modelling, testing and domain expertise. The review should be collaborative, evidence-based and repeated as the workload changes.

## 3. The six pillars
1. **Operational Excellence:** operate and evolve workloads through observability, automation, safe change and learning from incidents.
2. **Security:** protect identities, systems and data; maintain traceability; prepare for security events.
3. **Reliability:** recover from failures, test recovery, manage change and scale to demand.
4. **Performance Efficiency:** use resources efficiently and adapt as technology and demand change.
5. **Cost Optimization:** understand and control expenditure while meeting business requirements.
6. **Sustainability:** reduce environmental impact through efficient use of resources and architecture choices.
Pillars can conflict. Record the decision and rationale rather than claiming every trade-off can be eliminated.

## 4. Review preparation
Define workload boundaries, owners, users, criticality, data classification, Regions, dependencies, SLOs, RTO/RPO, compliance constraints and cost objectives. Gather architecture diagrams, IaC, deployment flow, incident history, dashboards, access model, backup evidence, load tests and cost data. Mark unknowns explicitly; do not convert assumptions into facts.

## 5. Review method
1. Describe the workload and its intended business outcome.
2. Map components, trust boundaries, data flows and dependencies.
3. Ask pillar questions and collect evidence.
4. Record risks, impact, likelihood, affected component and existing controls.
5. Prioritise actions by risk reduction, effort, dependency and owner.
6. Create an improvement plan with due dates and success measures.
7. Revisit findings after implementation and after material architecture changes.

## 6. Operational Excellence review
Questions:
- Are operational procedures documented and tested?
- Are deployments repeatable, reviewed and reversible?
- Are runbooks, on-call ownership and escalation paths clear?
- Do telemetry and alarms detect user impact?
- Are incidents reviewed and corrective actions tracked?
Evidence: deployment records, runbooks, alert tests, incident reviews, change failure rate and recovery time.
Typical actions: add health-based deployment gates, automate routine operations, define operational readiness review and remove alerts without owners.

## 7. Security review
Questions:
- Is workforce access federated and protected by MFA?
- Are workloads using roles and least privilege?
- Are secrets and keys managed and rotated?
- Are network boundaries and data flows understood?
- Are audit logs protected and findings triaged?
Evidence: IAM role/trust policies, SCPs, security groups, KMS policies, CloudTrail, GuardDuty, Config and vulnerability findings.
Typical actions: remove long-lived keys, reduce broad policies, centralise logs, encrypt sensitive data and rehearse incident response.

## 8. Reliability review
Questions:
- What are failure modes for each dependency?
- Are workloads distributed across AZs where required?
- Are quotas, capacity and scaling limits known?
- Are backups and restores tested against RPO/RTO?
- Is failover/failback documented and exercised?
Evidence: architecture, failure tests, backup job/restore records, replication lag, SLOs, quota reviews and incident history.
Typical actions: remove single points of failure, add graceful degradation, test restore and design idempotent recovery.

## 9. Performance Efficiency review
Questions:
- Are compute/storage/database choices measured against workload?
- Are bottlenecks identified using telemetry and load tests?
- Are caching, queues and asynchronous processing used appropriately?
- Are scaling policies based on useful signals?
Evidence: load-test results, p95/p99 latency, CPU/memory/IOPS, query plans, cache hit ratio and scaling history.
Typical actions: profile before scaling up, tune data access, right-size and test alternative instance families.

## 10. Cost Optimization review
Questions:
- Are costs allocated to owners and business units?
- Are budgets and anomaly alerts configured?
- Are idle/oversized resources identified?
- Are commitment decisions based on stable demand?
- Is unit cost measured?
Evidence: Cost Explorer, CUR, budgets, tag coverage, utilisation and before/after cost.
Typical actions: remove unused resources safely, right-size, optimise data transfer/storage lifecycle and measure cost per transaction.

## 11. Sustainability review
Questions:
- Is resource utilisation aligned with demand?
- Can workloads scale down during idle periods?
- Are efficient instance families and managed services appropriate?
- Are data retention and storage choices intentional?
Evidence: utilisation, scaling patterns, data growth, architecture alternatives and workload placement.
Typical actions: improve utilisation, schedule non-production, reduce unnecessary data retention and use efficient architectures while meeting resilience requirements.

## 12. Risk register template
For each finding capture:
- Unique ID and pillar.
- Workload/component and description.
- Evidence and date observed.
- Business impact and likelihood.
- Existing compensating controls.
- Recommended action and options considered.
- Priority, owner, target date and dependency.
- Acceptance/exception approver and expiry, if risk is retained.
- Verification evidence after remediation.
Do not close findings based only on a statement that a change was made; verify the outcome.

## 13. Example review: three-tier web application
Scope: Route 53 → CloudFront/WAF → ALB → application tier across AZs → private database; logs and metrics in central observability; backups copied to a protected recovery account.
Potential findings:
- Security: application tasks have broad S3 permissions → scope role to required bucket/prefix and verify denied access.
- Reliability: restore is configured but never tested → perform isolated restore and measure RTO/RPO.
- Operations: alarms have no runbook → assign owner, response steps and test notification.
- Performance: database connections saturate under load → test pooling and query behaviour.
- Cost: idle dev capacity remains overnight → schedule only after owner approval and recovery check.
- Sustainability: logs retained indefinitely without purpose → define retention by data class and compliance.
These are example hypotheses; validate against the actual workload before recording them as findings.

## 14. AWS tools that support reviews
- AWS Well-Architected Tool: record workload reviews and improvement plans.
- Trusted Advisor: checks across supported categories and plan-dependent features.
- Compute Optimizer: recommendations for supported compute resources based on utilisation.
- Cost Explorer/CUR/Budgets: cost visibility and optimisation.
- CloudWatch/X-Ray: operational telemetry and tracing.
- Config/Security Hub/GuardDuty/Inspector: configuration, posture, detection and vulnerability evidence.
Tools provide evidence and recommendations; owners must validate context and business impact.

## 15. Hands-on review exercise
1. Select a non-production workload and define scope.
2. Draw context, container and deployment diagrams.
3. Record SLO, RTO/RPO, cost target and data classification.
4. Review each of the six pillars using evidence.
5. Write at least two risks per pillar, or explicitly document why none were found.
6. Prioritise the top five improvements.
7. Create owner/date/success metric for each action.
8. Implement one low-risk improvement and verify it.
9. Repeat the review and record residual risk.

## 16. Interview questions and answers
**Q1. What is Well-Architected?** A framework for reviewing workloads and improving architecture across six pillars.

**Q2. Is it a compliance certification?** No; it is a design and review framework, not a certification or guarantee.

**Q3. What are the six pillars?** Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization and Sustainability.

**Q4. How do you prioritise findings?** By business impact, likelihood, exposure, effort, dependencies and risk reduction.

**Q5. RTO vs RPO?** RTO is target time to restore service; RPO is target maximum data loss measured in time.

**Q6. Why test backups?** A successful backup job does not prove that data and application dependencies can be restored.

**Q7. How do you handle conflicting pillars?** Document constraints, options, trade-offs, decision owner and review triggers.

**Q8. What makes a review effective?** Evidence, clear scope, actionable findings, accountable owners and verified outcomes.

## 17. Production checklist
Workload scope and owner; diagrams and dependencies; SLO/RTO/RPO; security and data classification; operational runbooks; tested deployment/rollback; AZ/Region resilience; tested backups/restores; performance evidence; cost allocation; sustainability opportunities; risk register; improvement owners; follow-up review date.

## 18. Official references
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [AWS Well-Architected Tool](https://docs.aws.amazon.com/wellarchitected/latest/userguide/intro.html)
- [AWS Well-Architected Labs](https://wellarchitectedlabs.com/)
- [Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
- [Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)
