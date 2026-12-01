# AWS CI/CD — CodePipeline, CodeBuild, CodeDeploy and GitHub Actions OIDC

## 1. Learning objectives
Design a source-to-production pipeline, build immutable artifacts, deploy safely, use approvals/rollback and authenticate GitHub Actions without long-lived AWS keys. Prerequisites: Git, Linux shell, IAM, S3 and deployment basics.

## 2. Pipeline architecture
    Git push / pull request
       ↓
    Validate → lint → tests → security scan
       ↓
    Build once → immutable artifact/image → registry
       ↓
    Deploy dev → verify → approval → production
       ↓
    Smoke tests / alarms / rollback
Build once and promote the same artifact. Avoid rebuilding a different binary after production approval.

## 3. CodePipeline
CodePipeline orchestrates stages/actions. Model source, build, test, deploy, artifacts, manual approvals, cross-account roles and failure handling. Keep production approval separate from validation and protect pipeline definitions.

## 4. CodeBuild
A project defines source, build environment, buildspec, service role, logs, cache and artifacts. Pin dependencies, make builds reproducible and grant only required permissions.
    version: 0.2
    phases:
      install:
        commands:
          - python -m pip install --requirement requirements.txt
      pre_build:
        commands:
          - python -m pytest
      build:
        commands:
          - echo "Build application artifact"
    artifacts:
      files:
        - '**/*'
Replace demonstration commands with real build/test steps. Container builds need deliberate Docker capability and ECR permissions. Never print secrets or environment dumps.

## 5. CodeDeploy
Understand in-place vs blue/green, deployment groups, AppSpec, lifecycle hooks, traffic shifting, health checks and rollback. Platform-specific hooks and configuration differ for EC2/on-premises, Lambda and ECS.

## 6. GitHub Actions OIDC
OpenID Connect lets a GitHub workflow request a short-lived identity token and exchange it with AWS STS for temporary role credentials. This avoids storing long-lived AWS access keys. Security depends on strict trust claims, repository governance and workflow permissions.

Example AWS role trust policy (replace placeholders):
    {
      "Version": "2012-10-17",
      "Statement": [{
        "Effect": "Allow",
        "Principal": {"Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"},
        "Action": "sts:AssumeRoleWithWebIdentity",
        "Condition": {
          "StringEquals": {
            "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
            "token.actions.githubusercontent.com:sub": "repo:OWNER/REPOSITORY:ref:refs/heads/main"
          }
        }
      }]
    }
Create the GitHub OIDC provider in AWS. Restrict subject to intended repository/branch or protected environment. Avoid broad wildcards for production.

Workflow:
    name: deploy
    on:
      push:
        branches: [main]
    permissions:
      id-token: write
      contents: read
    jobs:
      deploy:
        runs-on: ubuntu-latest
        steps:
          - uses: actions/checkout@v4
          - name: Configure AWS credentials
            uses: aws-actions/configure-aws-credentials@v4
            with:
              role-to-assume: AWS_ROLE_ARN
              aws-region: ap-south-1
          - name: Verify identity
            run: aws sts get-caller-identity
Use a protected GitHub variable for the role ARN. Pin third-party actions to full commit SHAs in production. Trust policy controls who assumes the role; permission policy controls what the assumed role can do.

## 7. Cross-account deployment
Use separate non-production and production roles. Allow the GitHub OIDC role to assume only intended roles. Protect production with environment reviewers and branch protection. Keep build and deploy identities separate where practical.

## 8. Supply-chain security
Use immutable artifact versions, checksums/provenance where available, dependency and image scanning, SBOM generation, protected artifact storage and audit logs. Avoid deploying mutable latest tags as the only release identifier.

## 9. Lab and CLI
In a sandbox account create an OIDC provider and a narrow IAM role. Configure a repository workflow with id-token: write and contents: read. Trigger from protected main branch and verify the assumed role:
    aws sts get-caller-identity
    aws codepipeline list-pipelines
    aws codebuild list-projects
    aws deploy list-applications
Remove lab role/provider after testing if unused.

## 10. Monitoring and troubleshooting
Track pipeline duration, failure rate, deployment frequency, change failure rate, recovery time, artifact age and scan findings.
- OIDC AccessDenied: inspect provider, audience and subject claims.
- Missing token permission: add id-token: write.
- Branch/environment mismatch: compare actual OIDC subject with trust condition.
- AssumeRoleWithWebIdentity denied: validate provider ARN and role trust.
- CodeBuild source/artifact failure: inspect service role, bucket/KMS policy and connection.
- Deploy hook failure: inspect lifecycle logs, agent, AppSpec and permissions.
- Artifact mismatch: compare digest and promote the same immutable artifact.
- Rollback failure: verify previous artifact, health checks and data migration compatibility.

## 11. Cost and interview questions
Costs include build minutes, pipeline actions, artifact/log storage, runners, targets and transfer. Cache safely, right-size build compute and retain required artifacts only.
Interview: CI vs CD; why build once; OIDC vs access keys; trust vs permission policy; blue/green vs in-place; why pin actions; rollback and schema compatibility.

## 12. Exercises and production checklist
Create restricted OIDC role; run tests; publish immutable artifact; require production approval; simulate failed deployment and rollback.
Checklist: protected branch; minimal workflow permissions; strict OIDC subject; least-privilege role; pinned actions; immutable artifacts; scans; approval; smoke tests; rollback; audit trail; retention/cost policy.

Official docs: [CodePipeline](https://docs.aws.amazon.com/codepipeline/latest/userguide/), [CodeBuild](https://docs.aws.amazon.com/codebuild/latest/userguide/), [CodeDeploy](https://docs.aws.amazon.com/codedeploy/latest/userguide/), [GitHub OIDC on AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws).