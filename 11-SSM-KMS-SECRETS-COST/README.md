# AWS Systems Manager, KMS, Secrets Manager and Parameter Store

## 1. Learning objectives
Operate EC2 fleets without public SSH, run commands and patches safely, automate operational workflows, understand KMS authorisation and envelope encryption, choose a configuration/secret store, rotate credentials and troubleshoot access failures. Prerequisites: IAM, EC2, Linux, VPC and basic cryptography concepts.

## 2. Systems Manager overview
AWS Systems Manager (SSM) provides fleet operations and automation capabilities. Important capabilities include:
- **Session Manager:** interactive shell access without opening inbound SSH/RDP.
- **Run Command:** execute approved commands on managed nodes.
- **State Manager:** maintain configuration state through associations.
- **Patch Manager:** coordinate patch baselines, scans and installation.
- **Automation:** runbooks for multi-step operational tasks.
- **Inventory:** collect software and configuration metadata.
- **Parameter Store:** hierarchical configuration and SecureString parameters.
Feature availability, supported platforms and pricing vary; verify current documentation.

## 3. Managed node prerequisites
A managed node needs a supported SSM Agent, an instance profile or hybrid activation permissions, and connectivity to Systems Manager endpoints. Connectivity may use internet/NAT or VPC interface endpoints for required services. Check DNS, endpoint security groups, routes, proxy settings, agent version and Region. Prefer an instance role over static AWS keys.

## 4. Session Manager lab
1. Launch a disposable EC2 instance in a private subnet.
2. Attach a least-privilege instance profile containing the required Systems Manager permissions.
3. Verify SSM Agent is installed and running.
4. Provide access to required SSM endpoints using NAT or VPC endpoints.
5. Confirm the instance appears as a managed node.
6. Start a session from the console or CLI.
7. Configure session logging to approved CloudWatch Logs or S3 destinations and restrict who can start sessions.
8. Verify CloudTrail audit events and close the session.
    aws ssm describe-instance-information --region ap-south-1
    aws ssm start-session --target i-REPLACE --region ap-south-1
Session Manager removes the need for inbound SSH but does not eliminate the need for IAM governance, endpoint security or audit logging.

## 5. Run Command and Automation
Run Command sends a document to selected managed nodes. Use tags and small target groups; test in development before production. Automation runbooks can coordinate actions across resources. Review document content, parameters, IAM role, concurrency, error thresholds, rate controls and rollback. Avoid broad commands such as recursive deletion or service restarts without explicit target verification.

Example harmless command:
    aws ssm send-command --instance-ids i-REPLACE --document-name AWS-RunShellScript --parameters commands="uptime,df -h" --region ap-south-1
Inspect command ID, invocation status, output and node identity. Command output may contain sensitive data; configure access and retention.

## 6. Patch Manager operating model
Define supported OS patch baselines, approval rules, maintenance windows, target tags, reboot behaviour and compliance reporting. Patch a pilot group, validate application health, then promote by environment. Take application-consistent backups where needed. A successful package installation does not prove the workload is healthy. Keep rollback/rebuild procedures and test kernel/application compatibility.

## 7. KMS fundamentals
AWS Key Management Service (KMS) manages cryptographic keys and authorised cryptographic operations. Understand:
- AWS owned keys, AWS managed keys and customer managed KMS keys.
- Key policy, IAM policy, grants and encryption context.
- Key aliases, rotation, key states, regional scope and multi-Region keys.
- Data keys and envelope encryption.
A KMS key policy is central to authorisation. An IAM allow alone may not grant access if the key policy does not permit the principal or delegate access appropriately. Explicit deny still wins.

## 8. Envelope encryption
Applications/services commonly generate or use a data key to encrypt bulk data locally; KMS protects the data key. The encrypted data key is stored alongside ciphertext. To decrypt, the application asks KMS to decrypt the data key and then decrypts the payload. This avoids sending large data through KMS cryptographic APIs. Protect plaintext data keys in memory and never log them.

CLI:
    aws kms list-keys --region ap-south-1
    aws kms describe-key --key-id KEY_ID --region ap-south-1
    aws kms get-key-policy --key-id KEY_ID --policy-name default --region ap-south-1
Key deletion has a waiting period and may make data unrecoverable. Do not schedule deletion as routine cleanup until all dependent data, snapshots, backups and replicas are accounted for.

## 9. Secrets Manager vs Parameter Store
**Secrets Manager** is designed for secret lifecycle and rotation workflows, with integrations/patterns for database credentials and application secrets. **Systems Manager Parameter Store** stores hierarchical configuration and SecureString parameters; tiers and throughput options affect capability and cost. Choose based on rotation, secret lifecycle, hierarchy, access pattern, integrations, governance and cost. Neither is a substitute for least-privilege access.

Examples:
    aws secretsmanager list-secrets --region ap-south-1
    aws secretsmanager get-secret-value --secret-id /app/prod/database --region ap-south-1
    aws ssm get-parameter --name /app/dev/feature-flag --with-decryption --region ap-south-1
Do not paste returned values into tickets, chat, shell history or logs. In applications, retrieve at runtime and cache only as long as the rotation and exposure requirements allow.

## 10. Secret rotation
A rotation workflow typically creates a new credential, updates the target system, validates it, and moves the secret's staging label to the new version. The rotation function needs network reachability and carefully scoped permissions to both the secret and target database/service. Design clients to refresh credentials safely; otherwise rotation can cause connection failures. Test rollback and partial-failure recovery.

## 11. Security architecture
Use instance/task/workload roles; separate key administrators from key users; scope SSM documents and targets; restrict Session Manager access; log sessions; encrypt parameters and secrets; rotate credentials; and audit policy changes. Do not place secrets in user data, AMIs, container layers, Terraform state/outputs, CI logs or plaintext environment files. Terraform sensitive flags mask display but do not automatically remove values from state.

## 12. Terraform patterns
    resource "aws_kms_key" "app" {
      description             = "Application data key"
      deletion_window_in_days = 30
      enable_key_rotation     = true
    }

    resource "aws_secretsmanager_secret" "db" {
      name                    = "app/database"
      recovery_window_in_days = 30
    }
A complete design needs carefully reviewed key policy, secret resource policy if cross-account, rotation configuration, IAM roles, logging, backup/replication and secret version management. Do not commit secret values or state files.

## 13. Monitoring and audit
Monitor managed-node online status, command success/failure, patch compliance, automation failures, secret rotation status, KMS access denied events and key disable/deletion changes. Use CloudTrail for API audit and CloudWatch for operational signals. Alert on secrets approaching expiry or rotation failure, and assign a response owner.

## 14. Troubleshooting
- **Node not managed:** verify agent, instance profile, DNS, endpoint connectivity, outbound rules, Region and agent logs.
- **Session start denied:** inspect caller IAM, instance role, Session Manager document, KMS/session logging permissions and endpoint configuration.
- **Run Command timed out:** check agent health, command invocation status, network, OS package locks and target availability.
- **Patch failed:** inspect baseline approval, OS support, repository access, package conflicts, maintenance window and reboot state.
- **KMS AccessDenied:** inspect key policy, IAM, grants, encryption context, Region, caller account and key state.
- **Secret retrieval denied:** inspect secret resource policy, caller IAM, KMS decrypt permissions, VPC endpoint policy and Region.
- **Rotation failed:** inspect rotation Lambda logs/role, database reachability, staging labels, target credential state and retry safety.
- **SecureString decrypt fails:** verify parameter type, KMS key, caller decrypt permissions and key policy.
- **Unexpected cost:** inspect secret count/API calls, advanced parameter tier, KMS requests, logs and automation execution.

## 15. Availability, backup and recovery
Protect KMS keys and secret metadata as critical dependencies. Understand regional boundaries and replication options for each service. Back up configuration and test application recovery when secrets are unavailable or rotated. Avoid key deletion and secret removal until retention, recovery and compliance requirements are met. Session logs should be stored in a protected central destination.

## 16. Cost and performance
Systems Manager capabilities may have different free/paid tiers and Region-specific charges. KMS charges may include keys and API requests; Secrets Manager charges include secret storage/API calls; Parameter Store advanced tiers/throughput and CloudWatch/S3 session logs can add cost. Check current pricing before enabling broad fleet operations or high-frequency retrieval. Cache secrets safely and avoid unnecessary KMS calls.

## 17. Interview questions and answers
**Q1. Session Manager vs SSH?** Session Manager uses IAM-controlled managed sessions and avoids inbound SSH; SSH requires network access and key/credential management.

**Q2. Run Command vs Automation?** Run Command executes a document on managed nodes; Automation orchestrates multi-step runbooks across supported resources.

**Q3. KMS key policy vs IAM policy?** Key policy governs access to the KMS key and may delegate to IAM; both policy layers can affect authorisation.

**Q4. What is envelope encryption?** Data is encrypted with a data key and the data key is protected by a KMS key.

**Q5. Secrets Manager vs Parameter Store?** Secrets Manager emphasises secret lifecycle/rotation; Parameter Store provides hierarchical configuration and secure parameters with tier options.

**Q6. Why use instance roles?** They provide temporary credentials and avoid distributing long-lived access keys.

**Q7. Why can rotation break an application?** Existing clients may retain stale credentials or the rotation workflow may update the target before clients refresh.

**Q8. Why is key deletion dangerous?** Data encrypted under that key may become unrecoverable when the key is permanently deleted.

## 18. Hands-on exercises and production checklist
Exercises: connect to private EC2 using Session Manager; run a harmless command on tagged nodes; patch a dev group; create an encrypted SecureString; create a secret and retrieve it from an application role; inspect KMS key policy; simulate a rotation failure in a lab.

Checklist: managed nodes online; no public SSH required; session logging; scoped Run Command; staged patching; least-privilege KMS policies; key recovery plan; secrets rotation tested; no secrets in source/state/logs; audit alerts; cost review.

## 19. Glossary and official references
- SSM: Systems Manager; KMS: Key Management Service; CMK (legacy term): customer-managed key; DEK: data encryption key; IAM: Identity and Access Management.
- [Systems Manager User Guide](https://docs.aws.amazon.com/systems-manager/latest/userguide/)
- [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [KMS Developer Guide](https://docs.aws.amazon.com/kms/latest/developerguide/)
- [Secrets Manager User Guide](https://docs.aws.amazon.com/secretsmanager/latest/userguide/)
- [Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)
