# AWS CI/CD: CodePipeline, CodeBuild, CodeDeploy and GitHub Actions OIDC

## Pipeline architecture
A common delivery flow is source -> build/test -> artifact -> deploy -> verify. CodePipeline orchestrates stages; CodeBuild runs build commands; CodeDeploy coordinates supported deployment targets and strategies. GitHub Actions can provide source-driven workflows and assume AWS roles using OIDC.

## CodePipeline
Model stages, actions, artifacts, approvals and failure handling. Keep production promotion separate from build validation and protect pipeline changes.

## CodeBuild
A build project defines source, environment, buildspec, service role, logs, cache and artifacts. Give the service role only the permissions needed to read source, publish artifacts and deploy.

Example buildspec:
```yaml
version: 0.2
phases:
  install:
    commands:
      - echo "Install pinned dependencies"
  pre_build:
    commands:
      - echo "Run lint and tests"
  build:
    commands:
      - echo "Build application artifact"
artifacts:
  files:
    - '**/*'
```
Replace demonstration commands with real reproducible tests and build steps.

## CodeDeploy
Understand in-place vs blue/green deployments, deployment groups, AppSpec files, lifecycle hooks, traffic shifting, health checks and automatic rollback. Confirm platform support because deployment targets and features differ.

## GitHub Actions with AWS OIDC
OIDC allows a GitHub workflow to exchange a short-lived identity token for temporary AWS role credentials. No long-lived AWS access key needs to be stored in GitHub secrets.

### AWS trust policy concept
Restrict the GitHub OIDC provider and token claims such as audience and subject. Example subject restriction for one repository's main branch:
```json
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
```
Replace account/repository placeholders. Prefer environment-based subjects and GitHub environment protection for production deployments.

### Workflow example
```yaml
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
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: ap-south-1
      - name: Verify identity
        run: aws sts get-caller-identity
```
Pin third-party actions to full commit SHAs in production and protect workflow files. Configure the IAM role permissions separately and minimally.

## Security and operations
Use artifact integrity checks, dependency/image scanning, approvals, environment protections, immutable versioning, deployment health checks, rollback and audit logs. Never echo credentials or tokens. Separate build and deploy roles where practical.

## Interview checkpoints
Explain CI vs CD, artifact promotion, buildspec, AppSpec, blue/green vs rolling, OIDC vs static access keys, trust policy subject restrictions, GitHub environments, action pinning and rollback.
