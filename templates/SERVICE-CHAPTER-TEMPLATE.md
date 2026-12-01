# Standard AWS Service Chapter Template

This is the mandatory documentation standard for every AWS service and major sub-service. The reference LWM-APIGateway demonstrates the desired beginner-friendly teaching style: plain definitions, analogies, examples, architecture, console walkthroughs, code, troubleshooting and interview preparation. Do not publish a short overview and label it complete.

## Required sections for every service

1. Learning objectives and prerequisites.
2. Simple definition and the problem the service solves.
3. Real-world analogy, including where the analogy stops being accurate.
4. Why the service exists; benefits, limitations and when not to use it.
5. Core concepts and terminology with detailed examples and comparison tables.
6. Architecture diagram (Mermaid), components, trust boundaries and data/request flow.
7. How it works: lifecycle, control plane/data plane where relevant, availability, scaling and failure behavior.
8. Service variants, tiers and selection criteria.
9. Integrations with other AWS services and complete architecture patterns.
10. AWS Console lab with numbered clicks, exact example values, validation and expected results.
11. AWS CLI commands with flag explanations, placeholders, expected output shape and verification.
12. SDK/application code example where relevant, with explanation and error handling.
13. Infrastructure as Code: Terraform and/or CloudFormation/CDK, variables, outputs, plan/diff, deploy and destroy.
14. End-to-end real-world project with business scenario, architecture, repository structure, tests and cleanup.
15. Security: IAM, network, encryption, secrets, logging, threats and least-privilege examples.
16. Monitoring and operations: CloudWatch metrics/logs/alarms, dashboards, SLO signals and runbooks.
17. Troubleshooting: symptom → causes → diagnostic commands/logs → fix → verification; at least five scenarios.
18. High availability, backup and disaster recovery; RPO/RTO where relevant.
19. Cost and performance optimization, pricing dimensions, cost traps, quotas and trade-offs.
20. Interview questions and explained answers at beginner, intermediate, advanced and scenario levels.
21. Guided hands-on exercises, independent challenges, expected outcomes and cleanup.
22. Production readiness checklist, glossary and official documentation references.

## Quality gates

- Explain acronyms on first use.
- Keep commands internally consistent and executable after placeholders are supplied.
- Label every placeholder. Never invent account IDs, credentials or live endpoints.
- Include verification steps, not just resource-creation commands.
- Mark destructive and billable operations; provide cleanup steps.
- Explain limitations and compare similar services.
- Write original AWS-specific material; do not copy text from the reference repository.
- Verify current AWS documentation for pricing, quotas, Region support and console changes.
- A chapter is complete only when all applicable sections are present and reviewed.
