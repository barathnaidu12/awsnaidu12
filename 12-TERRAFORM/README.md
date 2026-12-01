# Terraform on AWS — Infrastructure as Code from Beginner to Production

## 1. Learning objectives
Write declarative AWS infrastructure, understand providers/resources/data sources/modules/state, collaborate using a remote backend, detect drift, import existing resources, use reusable environments and deploy through approval-gated CI. Prerequisites: AWS IAM, CLI, JSON and basic networking.

## 2. What is Infrastructure as Code?
Infrastructure as Code (IaC) represents infrastructure in version-controlled configuration. Terraform compares desired configuration, its state snapshot and real infrastructure to propose changes. IaC improves repeatability, reviewability and recovery, but it does not make a change automatically safe: a plan can still delete or replace production resources.

## 3. Terraform architecture and workflow
    .tf configuration
          |
      terraform init  → providers/modules/backend
          |
      terraform fmt / validate
          |
      terraform plan  → proposed create/update/delete
          |
      peer review / policy checks / approval
          |
      terraform apply → AWS APIs
          |
      state + outputs + drift review

Important terms:
- Provider: plugin that talks to an API such as AWS.
- Resource: object Terraform manages.
- Data source: reads information about an existing object.
- Module: reusable group of resources and inputs/outputs.
- State: mapping between Terraform addresses and real resource IDs.
- Backend: location and coordination mechanism for state.
- Plan: proposed actions before applying.

## 4. Project structure
    infra/
      versions.tf
      providers.tf
      variables.tf
      main.tf
      outputs.tf
      terraform.tfvars.example
      modules/
        network/
        security/
        compute/
      environments/
        dev/
        stage/
        prod/
Keep reusable modules focused. Separate environment configuration and permissions. Pin provider versions and commit .terraform.lock.hcl. Never commit .terraform/, state, credentials or real secret tfvars.

## 5. Minimal AWS example
    terraform {
      required_version = ">= 1.5.0"
      required_providers {
        aws = {
          source  = "hashicorp/aws"
          version = "~> 5.0"
        }
      }
    }

    provider "aws" {
      region = var.aws_region
    }

    variable "aws_region" {
      type    = string
      default = "ap-south-1"
    }

    variable "bucket_name" {
      type        = string
      description = "Globally unique bucket name"
    }

    resource "aws_s3_bucket" "learning" {
      bucket = var.bucket_name
      tags = {
        Environment = "lab"
        ManagedBy   = "terraform"
      }
    }

    output "bucket_name" {
      value = aws_s3_bucket.learning.id
    }
For a real bucket, add public access block, encryption, versioning, lifecycle, ownership controls, logging and required retention. Use a unique name and confirm Region.

## 6. Essential commands
    terraform fmt -recursive
    terraform init
    terraform validate
    terraform plan -out=tfplan
    terraform show tfplan
    terraform apply tfplan
    terraform output
    terraform state list
    terraform destroy
Run fmt/validate before planning. Review every create/update/replace/delete. Applying a saved plan executes that plan; protect the file because it may contain sensitive values. Destroy only disposable lab infrastructure after checking dependencies and retained data.

## 7. Variables, locals and outputs
Use typed variables with descriptions, validation and sensible defaults. Use locals for derived values that improve readability. Outputs should expose useful identifiers, not credentials. Marking a value sensitive masks some display output but does not guarantee it is absent from state or plans. Use a secret manager and short-lived credentials.

## 8. Modules
A module should have a clear responsibility, small interface, documented inputs/outputs and examples. A network module may create subnets/routes; a workload module may consume subnet IDs rather than creating its own unrelated network. Avoid a generic mega-module with dozens of booleans. Pin module versions or source refs for repeatability.

## 9. State and remote backend
State maps Terraform addresses to actual resources and can contain sensitive attributes. Local state is unsuitable for shared production workflows. Use an approved remote backend with encryption, access control, versioning/recovery and supported locking/consistency. For S3 backends, follow current Terraform backend guidance and configure the supported lock mechanism for the Terraform version in use. Restrict state access as carefully as production secrets.

## 10. Environments and team collaboration
Separate dev/stage/prod state and access. Workspaces create separate state instances but are not a complete security boundary. For strong isolation, use separate AWS accounts, backend locations and deployment roles. Run fmt, validate, tests, policy/security scans and plan in CI. Apply only the reviewed plan after approval. Use OIDC/federation to obtain short-lived AWS credentials instead of stored access keys.

## 11. Import, moved resources and drift
Import associates an existing cloud resource with a Terraform address; configuration must then match the real object. Use import blocks or the supported CLI workflow for the chosen Terraform version, then inspect the plan. Moved blocks help refactor resource addresses without recreating resources. Drift occurs when actual infrastructure differs from configuration/state. Decide deliberately whether to reconcile the cloud resource or update code; do not blindly apply.

## 12. Dependencies and lifecycle
Terraform infers dependencies from references. Use depends_on only when a real dependency is not expressed through data references. Lifecycle settings such as create_before_destroy, prevent_destroy and ignore_changes can help but can also hide drift or block intended changes. Review immutable attributes that force replacement and consider application/data migration before changing them.

## 13. Security and policy
Use IAM roles, short-lived credentials, least-privilege deployment roles, encrypted remote state and protected CI environments. Scan for public S3, open security groups, wildcard IAM, unencrypted storage and exposed secrets. Use policy-as-code to enforce organisational guardrails. Never put access keys/passwords in source, command history or committed tfvars. Protect plan artifacts and restrict who can apply.

## 14. Terraform with AWS CLI and identity
Before applying, confirm the identity and Region:
    aws sts get-caller-identity
    aws configure list
    terraform providers
    terraform workspace show
A wrong profile or Region can create resources in an unintended account. Prefer explicit provider configuration/assume-role and CI identity federation. Avoid relying on ambiguous environment variables on developer machines.

## 15. End-to-end project: private VPC and application
Create a reusable network module with two AZs, public/private subnets, route tables and controlled NAT/endpoints. Add security groups, an EC2 or ECS workload, IAM role, encrypted storage, log group and alarms. Use separate dev/prod accounts or isolated states. Run fmt, validate, plan, review, apply, verify and destroy the lab. Add CI validation and an approval-gated apply stage.

## 16. Troubleshooting
- **Provider authentication fails:** check STS identity, profile, environment variables, assume-role trust and CI OIDC claims.
- **Wrong Region/account:** inspect provider aliases, profile and account ID before applying.
- **State lock:** identify active run and backend lock owner; never force-unlock until confirmed stale and owned by your workflow.
- **Resource already exists:** import it or adjust design; do not blindly create a duplicate.
- **Unexpected replacement:** inspect immutable attribute diff and provider documentation; consider migration.
- **Dependency cycle:** remove circular references or split modules/resources.
- **AccessDenied:** identify the exact API action/resource and inspect IAM, SCP, boundary and resource policy.
- **Drift:** compare actual change with approved configuration and reconcile intentionally.
- **Backend cannot initialise:** check backend credentials, bucket/key, permissions, Region, encryption and lock setup.
- **Plan differs between machines:** check Terraform/provider versions, lock file, variables, workspace, environment and state freshness.

## 17. Cost, reliability and operations
Terraform itself does not charge for AWS resources; the infrastructure it provisions does. Estimate costs before apply, use budgets, tag resources and clean lab environments. Apply changes in small reviewable units. Keep backups of state and test state recovery. Avoid multiple IaC tools owning the same resource.

## 18. Interview questions and answers
**Q1. Declarative vs imperative?** Declarative describes desired end state; Terraform calculates actions to converge toward it.

**Q2. Why state?** It maps configuration addresses to real resources and stores attributes needed to plan changes.

**Q3. Why remote state?** Team collaboration, shared state, access control, backup and locking/consistency.

**Q4. Resource vs data source?** A resource manages lifecycle; a data source reads an existing object.

**Q5. Module?** A reusable package of resources with defined inputs and outputs.

**Q6. Import?** Bring an existing resource under Terraform state management, then write matching configuration.

**Q7. Drift?** Difference between actual infrastructure and declared/recorded configuration.

**Q8. Workspace vs account isolation?** Workspaces separate state instances but do not provide strong security isolation; separate accounts/backends are stronger boundaries.

**Q9. Why plan review?** It reveals destructive, replacing and permission-affecting changes before execution.

## 19. Hands-on exercises and production checklist
Exercises: create encrypted private S3 bucket; build reusable VPC module; import a test resource; configure remote state and locking; add CI fmt/validate/plan; use OIDC; detect drift; practise state recovery in a sandbox.

Checklist: pinned Terraform/provider versions; committed lock file; remote encrypted state; restricted state access; IAM role/OIDC; no secrets in Git; policy checks; reviewed plan; approval for prod; backup/restore state; tags/budgets; documented ownership.

## 20. Glossary and official references
- HCL: HashiCorp Configuration Language; IaC: Infrastructure as Code; OIDC: OpenID Connect; drift: real-world state differs from declared configuration.
- [Terraform language](https://developer.hashicorp.com/terraform/language)
- [Terraform state](https://developer.hashicorp.com/terraform/language/state)
- [AWS provider documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3)
- [Terraform CLI](https://developer.hashicorp.com/terraform/cli)
