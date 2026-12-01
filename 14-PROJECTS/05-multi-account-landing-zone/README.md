# Project 5 — Secure Multi-Account Landing Zone

## Outcome
Design and, in a dedicated lab organization, implement account separation, centralized audit logging, identity federation, preventive guardrails and delegated security administration.

## Target structure
Management account; Security OU with audit and log archive accounts; Infrastructure OU with network/shared services; Workloads OU with production and non-production; Sandbox OU for experiments. Keep workloads out of the management account.

## Build sequence
1. Document account purpose, owners, contact addresses, data classification, Region policy and budget.
2. Secure management account root access, MFA, recovery contacts and tightly controlled administrative roles.
3. Establish IAM Identity Center/federation and role-based access; avoid long-lived IAM users.
4. Enable organization CloudTrail and centralize logs into a protected log archive account. Validate delivery and retention.
5. Configure AWS Config aggregation and supported delegated administrator services in the security account.
6. Create OUs and apply a small set of tested SCP guardrails in sandbox first.
7. Define account vending/onboarding, offboarding, break-glass and incident-access procedures.
8. Test a harmless SCP denial, log integrity/access boundaries and member-account recovery path.
9. Document drift response and quarterly access/control review.

## Evidence and controls
Include sanitized OU diagram, policy JSON, account inventory (IDs redacted), CloudTrail delivery test, Config status, delegated admin state, budget configuration and a guardrail test report. SCPs set maximum permissions and do not grant access. Do not apply broad Region-deny or allow-list SCPs without full service/global endpoint analysis.

## Cost and cleanup
Organizations has no separate charge for the core organization feature, but Config, CloudTrail data events, Security Hub, GuardDuty, log storage, transfer and Control Tower-related resources can incur costs. This project changes account-wide governance; only use a disposable organization and follow AWS-supported landing-zone teardown guidance.