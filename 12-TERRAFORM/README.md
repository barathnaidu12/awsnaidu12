# Terraform on AWS

## Infrastructure as Code
Terraform describes desired infrastructure declaratively. The workflow is init → fmt/validate → plan → review → apply → verify. State maps configuration to real resources and must be protected.

## Minimal example
```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
provider "aws" {
  region = "ap-south-1"
}
resource "aws_s3_bucket" "example" {
  bucket = "replace-with-globally-unique-name"
}
```

## Commands
```bash
terraform fmt -recursive
terraform init
terraform validate
terraform plan
terraform apply
terraform destroy
```

Review every plan. Never commit state files, plan files containing secrets, credentials or .terraform directories. Use a remote encrypted state backend with locking for team environments.

## Key concepts
Providers, resources, data sources, variables, outputs, modules, dependencies, state, drift and workspaces. Pin provider versions and review upgrades.

## Troubleshooting
Check credentials/STS identity, Region, quotas, provider constraints, state lock, import requirements, dependency graph and API error messages.

Interview: declarative vs imperative, state purpose, drift, modules, remote backend, locking and lifecycle meta-arguments.

Docs: https://developer.hashicorp.com/terraform/docs
