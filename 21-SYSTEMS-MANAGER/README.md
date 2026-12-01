# AWS Systems Manager

## Purpose
Systems Manager (SSM) provides operational capabilities for managing AWS and hybrid nodes, including Session Manager, Run Command, Patch Manager, State Manager, Inventory and Parameter Store.

## Session Manager
Session Manager provides managed shell access without opening inbound SSH/RDP ports when prerequisites are met. Nodes need a supported SSM Agent, appropriate instance permissions and network connectivity to SSM endpoints.

## CLI
```bash
aws ssm describe-instance-information
aws ssm start-session --target i-xxxxxxxxxxxxxxxxx
aws ssm list-command-invocations --details
aws ssm get-parameter --name /app/config/example
```

## Console lab
1. Attach an appropriate SSM instance role to a disposable EC2 instance.
2. Ensure agent and network connectivity to required SSM endpoints.
3. Confirm the node appears as a managed node.
4. Start a Session Manager session.
5. Run a harmless command and inspect session preferences/logging.
6. Test Run Command on a controlled target.
7. Remove lab resources and access permissions after validation.

## Security and operations
Use least privilege, session logging to approved S3/CloudWatch destinations, KMS encryption where appropriate, patch baselines, maintenance windows and change approvals. Parameter Store SecureString relies on KMS permissions.

## Troubleshooting
Check agent service/version, instance profile, endpoint DNS/routes, VPC endpoints/NAT, SSM managed-node status, IAM policy and KMS decrypt access.

Interview: Session Manager vs SSH; Run Command; State Manager; Patch Manager; Parameter Store vs Secrets Manager.

Docs: https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html
