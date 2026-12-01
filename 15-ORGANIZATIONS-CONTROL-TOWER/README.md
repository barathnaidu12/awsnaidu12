# AWS Organizations and Control Tower — Multi-Account Governance

## 1. Learning objectives
Design an account hierarchy, explain SCP evaluation, create OUs and guardrails safely, understand Control Tower landing zones, centralize security operations and troubleshoot enrollment/drift. Prerequisites: IAM, CloudTrail, AWS Config and billing.

## 2. Why multiple accounts?
An AWS account is an isolation, quota and billing boundary. Separate management, security, log archive, shared infrastructure, production, non-production and sandbox accounts to reduce blast radius and clarify ownership. Keep ordinary workloads out of the Organizations management account.

## 3. Organizations concepts
An organization has a management account, member accounts, a root and optional organizational units (OUs). Policies attach to roots, OUs or accounts. Consolidated billing combines billing visibility and eligible benefits; it does not merge resources.

A service control policy (SCP) defines the maximum permissions available to principals in member accounts. It does not grant permissions. IAM must still allow the action. An applicable explicit SCP deny blocks an IAM allow. SCPs are not a substitute for management-account protection.

## 4. Example OU hierarchy
    Root
      Security OU: audit, log archive
      Infrastructure OU: network, shared services
      Workloads OU: production, non-production
      Sandbox OU: experiments

Use OUs where accounts share guardrails. Document owners, account purpose, data classification, budget, contact and lifecycle.

## 5. SCP evaluation and safe rollout
Start with a small set of preventive guardrails. Test in a sandbox OU before moving production accounts. Region-deny SCPs require care: exempt necessary global-service operations and validate every deployment, identity and security workflow. An SCP allow-list can unintentionally block required services because permissions are inherited through the hierarchy.

Illustrative deny policy (not a universal production policy):
    {
      "Version": "2012-10-17",
      "Statement": [{
        "Effect": "Deny",
        "NotAction": ["iam:*", "organizations:*", "route53:*", "cloudfront:*"],
        "Resource": "*",
        "Condition": {
          "StringNotEquals": {
            "aws:RequestedRegion": ["ap-south-1", "us-east-1"]
          }
        }
      }]
    }
Review global services, service-linked roles, required Regions and deployment tooling before applying.

## 6. Control Tower
AWS Control Tower establishes a governed multi-account landing zone using Organizations and integrated AWS services. It provides account provisioning workflows, baseline governance and controls. Account Factory standardizes account creation. Controls can be preventive, detective or proactive; availability and implementation vary. Control Tower does not design application security or replace operations teams.

## 7. Landing-zone implementation
1. Inventory accounts, identity, billing, Regions, workloads and compliance needs.
2. Secure management account with MFA, minimal admins and monitored root access.
3. Define home Region and review prerequisites/cost.
4. Establish security and log archive accounts.
5. Configure landing zone, identity and centralized logging.
6. Create OUs and apply baseline controls gradually.
7. Enroll existing accounts only after checking prerequisites and drift.
8. Provision new accounts through Account Factory.
9. Delegate supported security services to security account.
10. Test break-glass access, audit delivery and account lifecycle procedures.

## 8. Console lab
Use a dedicated lab organization. Create a Sandbox OU and move a disposable member account into it. Attach a harmless test SCP, assume a test role in the member account and verify the effect. Remove the SCP and verify recovery. Do not experiment on a production organization or enable a landing zone without reviewing its prerequisites.

## 9. CLI
    aws organizations describe-organization
    aws organizations list-accounts
    aws organizations list-roots
    aws organizations list-organizational-units-for-parent --parent-id ROOT_ID
    aws organizations list-policies --filter SERVICE_CONTROL_POLICY
    aws organizations describe-policy --policy-id POLICY_ID
    aws organizations list-policies-for-target --target-id TARGET_ID --filter SERVICE_CONTROL_POLICY

Replace placeholders with returned IDs. Verify the target account/OU before every mutation.

## 10. Terraform starter
    resource "aws_organizations_organization" "org" {
      feature_set = "ALL"
    }
    resource "aws_organizations_organizational_unit" "sandbox" {
      name      = "Sandbox"
      parent_id = aws_organizations_organization.org.roots[0].id
    }

Existing organization lifecycle is sensitive. Import and manage existing resources carefully; do not casually replace the organization or detach policies.

## 11. Identity, audit and security
Prefer IAM Identity Center/federation and role assumption over long-lived IAM users. Use delegated administrator accounts for supported services. Centralize organization CloudTrail trails and AWS Config aggregation; protect log archive bucket and KMS policies from workload administrators. Validate delivery and alert on trail/config changes. SCPs are guardrails, not identity policies or detective controls.

## 12. Monitoring and troubleshooting
Track account creation/deletion, OU moves, SCP changes, Control Tower drift, guardrail violations, CloudTrail delivery and Config recorder health.
- Access denied after OU move: inspect inherited SCPs and explicit denies, then IAM/resource policies.
- Enrollment fails: check supported Region, existing Config/CloudTrail resources, required roles and prerequisites.
- Guardrail drift: identify manual changes and reconcile through the owning workflow.
- Account Factory fails: inspect provisioning events, quotas, unique email and identity prerequisites.
- Central logs missing: check organization trail, bucket/KMS policy and delivery role.
- Delegated admin not effective: verify service support, registration and Region enablement.
- Region restrictions break deployments: validate global-service exceptions and roll back from controlled admin path.

## 13. Cost and interview checkpoints
Organizations does not remove service costs. Control Tower, Config rules, CloudTrail data events, Security Hub, GuardDuty, log storage and transfer may incur charges. Budget per account.
Interview: SCP vs IAM (maximum boundary vs grant); OU vs account (policy grouping vs isolation boundary); Control Tower vs Organizations (landing-zone governance vs account/policy foundation); delegated admin; why protect management account; why isolate audit logs.

## 14. Exercises and production checklist
Draw an OU hierarchy; create a sandbox OU; attach/test/remove a non-destructive SCP; design central audit logs; write onboarding and break-glass runbooks.
Checklist: secure management account; MFA/root controls; delegated admin; log archive; organization trail; Config aggregation; OU ownership; tested SCPs; budgets; break-glass test; lifecycle process; drift response.

Official docs: [Organizations](https://docs.aws.amazon.com/organizations/latest/userguide/), [Control Tower](https://docs.aws.amazon.com/controltower/latest/userguide/), [SCP syntax](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_syntax.html).

## 15. Practical multi-account governance lab: policy lifecycle

Use a disposable AWS Organization/member account. Do not perform this exercise in an employer or production organization.

1. Record the management account ID, target OU ID and target account ID; confirm the CLI identity with aws sts get-caller-identity.
2. Inspect inherited policies with list-policies-for-target at the root, OU and account levels.
3. Create a narrowly scoped test SCP that denies one harmless, test-only action in the sandbox account. Do not use a broad region deny or an allow-list for a first exercise.
4. Attach it to the Sandbox OU, assume a role in the member account and confirm the expected denial.
5. Confirm that the policy did not grant any permissions; remove the SCP and retest the IAM-permitted action.
6. Save policy JSON, attachment target, test identity, timestamp and observed result as sanitized evidence.

Example read-only inventory:

    aws sts get-caller-identity
    aws organizations describe-organization
    aws organizations list-roots
    aws organizations list-accounts
    aws organizations list-policies --filter SERVICE_CONTROL_POLICY
    aws organizations list-policies-for-target --target-id ou-EXAMPLE-ID --filter SERVICE_CONTROL_POLICY

Before changing an attachment, retrieve the exact policy and target IDs. SCP changes can cause broad outages; maintain a tested management-account recovery path and understand that SCPs do not restrict principals in the management account in the same way as member accounts.

### Control Tower operational runbook

For drift or enrollment issues, capture the affected account, OU, landing-zone version, home Region, control identifier, recent account/configuration changes and relevant CloudTrail events. Check the Control Tower console's landing-zone and control status, AWS Config recorder/delivery channel state, required roles and service-linked roles. Correct drift through the owning Control Tower workflow where possible rather than making repeated manual edits to governed resources.

### Governance design exercise

Create a responsibility matrix for management, security/audit, network/shared-services, production and sandbox accounts. For each account specify owner, purpose, data classification, allowed Regions, baseline controls, budget, log destination, delegated services, break-glass procedure and decommission approval. A landing zone is not complete until onboarding, offboarding, incident access and log-retention processes are tested.
