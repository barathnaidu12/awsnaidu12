# Systems Manager, KMS, Secrets Manager and Cost Management

## Systems Manager
Systems Manager supports fleet operations including Session Manager, Run Command, Patch Manager, State Manager and Parameter Store. Capabilities and pricing vary by feature and Region.

### Session Manager lab
1. Attach an instance role with the required Systems Manager permissions.
2. Ensure SSM Agent is installed and running.
3. Provide connectivity to required Systems Manager endpoints through internet/NAT or VPC endpoints.
4. Start a Session Manager session without opening inbound SSH.
5. Review session logging and access controls.

~~~bash
aws ssm describe-instance-information
aws ssm start-session --target "$INSTANCE_ID"
aws ssm send-command --instance-ids "$INSTANCE_ID" --document-name "AWS-RunShellScript" --parameters commands="uptime"
~~~

## KMS
Key Management Service manages cryptographic keys and policy-controlled cryptographic operations. Understand key policies, IAM policies, grants, envelope encryption, rotation, aliases and regional scope. A key policy is central to authorization; an IAM allow alone may not be sufficient.

~~~bash
aws kms list-keys
aws kms describe-key --key-id "$KEY_ID"
aws kms get-key-policy --key-id "$KEY_ID" --policy-name default
~~~

Never expose plaintext data keys or key material in logs, tickets or source control.

## Secrets Manager and Parameter Store
Use Secrets Manager for managed secret storage and rotation workflows. Parameter Store stores configuration and SecureString parameters. Choose based on rotation needs, integrations, hierarchy, throughput and cost. Retrieve secrets at runtime using narrowly scoped IAM permissions and safe caching.

~~~bash
aws secretsmanager list-secrets
aws ssm get-parameter --name "/app/dev/feature-flag" --with-decryption
~~~

Never place secret values in shell history, CI logs, Terraform outputs or Git.

## Cost management
- Set AWS Budgets and billing alerts early.
- Use Cost Explorer and cost allocation tags.
- Right-size compute and databases; stop idle non-production resources.
- Evaluate S3 lifecycle/storage classes, data transfer, NAT Gateway, idle load balancers, unattached EBS volumes, snapshots and log retention.
- Use Savings Plans or Reserved Instances only after measuring stable usage and understanding commitment risk.
- Track cost per environment, team and workload.

~~~bash
aws ce get-cost-and-usage --time-period Start=2026-11-01,End=2026-12-01 --granularity MONTHLY --metrics UnblendedCost
aws budgets describe-budgets --account-id "$ACCOUNT_ID"
~~~
Billing APIs require appropriate permissions and usage data can be delayed.

## Operational checklist
Enforce MFA, roles and least privilege; prefer short-lived credentials; centralize audit logs; review KMS policies; rotate secrets; separate production and lab accounts; apply budgets and test recovery procedures.

## Troubleshooting and interview checkpoints
SSM: agent, instance profile, endpoint reachability, DNS and IAM. KMS: key state, Region, key policy, grants and encryption context. Secrets: resource policy, decrypt permissions, rotation health and version stages. Cost: billing permissions, date filters, linked accounts, tag activation and data freshness. Explain Session Manager vs SSH, Parameter Store vs Secrets Manager, KMS key policy vs IAM, envelope encryption and Savings Plans vs Reserved Instances.
