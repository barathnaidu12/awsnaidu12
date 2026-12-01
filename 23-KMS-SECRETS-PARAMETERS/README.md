# KMS, Secrets Manager and Parameter Store

## AWS KMS
KMS manages cryptographic keys used to protect data. Key policies are central to key access; IAM permissions alone may not grant access if the key policy does not allow it.

## Secrets Manager
Stores, retrieves and can rotate secrets such as database credentials. Applications should retrieve secrets at runtime using a workload role and cache safely where appropriate.

## Systems Manager Parameter Store
Stores configuration values and SecureString parameters encrypted with KMS. It is useful for hierarchical configuration and parameter management; compare features and pricing with Secrets Manager before choosing.

## CLI
```bash
aws kms list-aliases
aws secretsmanager list-secrets
aws ssm get-parameters-by-path --path /app --recursive
```

## Security checklist
Use customer-managed keys only when needed; understand key policy, grants, rotation and deletion windows. Never print secrets in CI logs or commit them to Git. Scope secret retrieval to exact ARNs and use VPC endpoints where appropriate.

## Troubleshooting
Check identity policy, key policy, grants, encryption context, Region, secret resource policy, KMS decrypt permissions, rotation status and parameter tier/type.

Interview: envelope encryption; KMS key policy vs IAM; AWS-managed vs customer-managed key; Secrets Manager vs Parameter Store; rotation; data key.

Docs: https://docs.aws.amazon.com/kms/latest/developerguide/overview.html, https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html and https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html
