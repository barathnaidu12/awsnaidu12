# CI/CD for AWS Workloads

## Pipeline stages
Source → build → unit tests → security/quality checks → artifact/image publish → deploy → smoke tests → approval/rollback.

## Common tools
GitHub Actions, Jenkins, AWS CodeBuild, CodePipeline and CodeDeploy can be combined depending on the team's delivery model.

## Example GitHub Actions workflow
```yaml
name: validate
on:
  push:
    branches: [main]
  pull_request:
jobs:
  checks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: python -m compileall .
```

For production, pin third-party actions to reviewed commit SHAs, protect environments, use OIDC federation to AWS instead of static access keys, and scope role permissions.

## Release safety
Use immutable artifacts, environment separation, deployment health checks, approvals for risky changes, rollback strategy and audit trails.

Interview: CI vs CD, blue/green vs rolling, artifact immutability, pipeline secrets and OIDC federation.

Docs: https://docs.github.com/en/actions
