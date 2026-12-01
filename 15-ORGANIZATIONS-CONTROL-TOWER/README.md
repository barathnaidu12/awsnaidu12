# AWS Organizations and Control Tower

## Why multi-account architecture?
Separate AWS accounts create security, billing and operational boundaries. Common accounts include management, security tooling, log archive, shared services, development, staging and production. Avoid using the Organizations management account for workloads.

## AWS Organizations
Organizations centrally manages accounts and organizational units (OUs). Service control policies (SCPs) define the maximum available permissions for principals in member accounts; they do not grant permissions. An SCP deny can block an action even when an IAM policy allows it.

### Core concepts
- Organization: hierarchy of accounts.
- Root and OU: group accounts for policy inheritance.
- Management account: administers organization and consolidated billing.
- Delegated administrator: member account authorized to administer supported services.
- SCP: organization-level permission guardrail.
- Consolidated billing: combines billing visibility and eligible discounts.

## AWS Control Tower
Control Tower provides a governed multi-account landing zone using Organizations, account provisioning and controls. Account Factory helps provision accounts consistently. Controls can be preventive, detective or proactive; availability and implementation depend on the control.

## Implementation outline
1. Plan account structure, OU boundaries, identity model, Regions and naming/tagging standards.
2. Establish a dedicated management account and secure root access with MFA.
3. Enable Organizations and decide whether all features are required.
4. Set up Control Tower in a supported home Region after reviewing prerequisites and cost.
5. Create security/log archive accounts and enroll accounts into appropriate OUs.
6. Configure identity federation, delegated administration, central logging and security findings.
7. Apply SCPs incrementally; test in a sandbox OU before production.
8. Validate account vending, guardrails, drift detection and incident access.

## CLI discovery
```bash
aws organizations describe-organization
aws organizations list-accounts
aws organizations list-roots
aws organizations list-organizational-units-for-parent --parent-id "$ROOT_ID"
aws organizations list-policies --filter SERVICE_CONTROL_POLICY
```

## Terraform starter
```hcl
resource "aws_organizations_organization" "org" {
  feature_set = "ALL"
}

resource "aws_organizations_organizational_unit" "workloads" {
  name      = "Workloads"
  parent_id = aws_organizations_organization.org.roots[0].id
}
```
Organization and Control Tower lifecycle management has important prerequisites and ownership implications. Do not import or alter an existing organization casually.

## Security, operations and troubleshooting
Protect the management account, use federated access, centralize CloudTrail and configuration data, protect log archive access, test break-glass procedures and review SCP inheritance. Diagnose account enrollment failures through prerequisites, supported Region, IAM permissions, existing resources and Control Tower drift status.

## Interview checkpoints
Explain OU vs account, SCP vs IAM policy, management vs delegated administrator, Control Tower vs Organizations, preventive vs detective controls, landing zone design and why production workloads should not run in the management account.

## Exercises
Draw a three-account organization; create a sandbox OU and a non-destructive SCP guardrail; explain how you would centralize audit logs and security findings. Use a dedicated lab organization only.
