# AWS IAM — Identity and Access Management (Detailed Learning Chapter)

## Section 1: What is IAM?

AWS Identity and Access Management (IAM) controls who can access AWS resources and what actions they can perform. IAM is the authorization layer behind console actions, CLI commands, SDK calls and service-to-service access.

**Simple analogy:** an office badge proves who you are; the access list decides which rooms you may enter. In AWS, credentials identify the caller and policy evaluation decides whether the requested API action is allowed.

## Section 2: Authentication vs authorization

- Authentication: establish the identity of the caller.
- Authorization: decide whether that identity may perform an action on a resource.
- Principal: the identity making the request.
- Policy: a JSON document describing permissions.
- Explicit deny: a deny statement that overrides an applicable allow.
- Implicit deny: no applicable allow exists.

An IAM policy does not make a resource network reachable. Network controls, service policies and resource policies may also apply.

## Section 3: IAM components

| Component | Purpose | Example |
|---|---|---|
| User | Persistent IAM identity, often legacy | Legacy automation identity |
| Group | Organize IAM users | Read-only team |
| Role | Assumable identity with temporary credentials | EC2 workload role |
| Identity policy | Permissions attached to identity | Allow reading a bucket |
| Resource policy | Permissions attached to resource | S3 bucket policy |
| Trust policy | Who may assume a role | EC2 service principal |
| Permission boundary | Maximum permissions an identity policy may grant | Developer role boundary |
| SCP | Organization-level maximum permission guardrail | Deny disabling audit |
| Session policy | Further restricts an assumed-role session | Temporary limited access |

SCPs, permission boundaries and session policies do not grant permissions by themselves.

## Section 4: IAM policy structure

Example policy allowing list and read access to one bucket only:

    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "ListBucket",
          "Effect": "Allow",
          "Action": "s3:ListBucket",
          "Resource": "arn:aws:s3:::example-learning-bucket"
        },
        {
          "Sid": "ReadObjects",
          "Effect": "Allow",
          "Action": "s3:GetObject",
          "Resource": "arn:aws:s3:::example-learning-bucket/*"
        }
      ]
    }

Policy elements:
- Version: policy language version.
- Statement: one or more permission statements.
- Effect: Allow or Deny.
- Action: API operations.
- Resource: resource ARN.
- Condition: optional context restriction such as MFA or source endpoint.
- Sid: optional statement identifier.

Bucket-level and object-level S3 actions use different ARN patterns. A wrong ARN scope is a common reason for AccessDenied.

## Section 5: Role trust and permission policies

A role has two separate questions:
1. Who can assume it? The trust policy answers this.
2. What can the assumed role do? Its permissions policies answer this.

Example EC2 trust policy:

    {
      "Version": "2012-10-17",
      "Statement": [{
        "Effect": "Allow",
        "Principal": {"Service": "ec2.amazonaws.com"},
        "Action": "sts:AssumeRole"
      }]
    }

Attach the role to EC2 through an instance profile. Applications receive temporary credentials through instance metadata. Prefer IMDSv2 and never hardcode access keys in source code or user data.

## Section 6: Console lab — create a least-privilege role

1. Open IAM → Roles → Create role.
2. Choose AWS service as trusted entity and EC2 as use case.
3. Create a custom policy that grants only S3 ListBucket and GetObject on a lab bucket.
4. Name the role LabS3ReadOnlyRole and review its trust policy.
5. Create a disposable EC2 instance with this instance profile.
6. Connect using Systems Manager Session Manager where possible.
7. Run aws sts get-caller-identity to verify the role.
8. Read an approved object from the bucket.
9. Attempt a write and confirm that it is denied.
10. Remove lab resources and the role when finished.

Do not use the root user for routine tasks. Enable MFA and protect emergency access.

## Section 7: CLI commands

    aws sts get-caller-identity
    aws iam list-users
    aws iam list-roles
    aws iam get-role --role-name LabS3ReadOnlyRole
    aws iam list-attached-role-policies --role-name LabS3ReadOnlyRole
    aws iam list-role-policies --role-name LabS3ReadOnlyRole

Simulate a supported action:

    aws iam simulate-principal-policy \
      --policy-source-arn arn:aws:iam::123456789012:role/LabS3ReadOnlyRole \
      --action-names s3:GetObject \
      --resource-arns arn:aws:s3:::example-learning-bucket/sample.txt

Replace placeholders with your account and resources. The simulator does not reproduce every possible resource-policy or service-specific condition.

## Section 8: Terraform role example

    resource "aws_iam_role" "app" {
      name = "lab-application-role"
      assume_role_policy = jsonencode({
        Version = "2012-10-17"
        Statement = [{
          Effect = "Allow"
          Principal = { Service = "ec2.amazonaws.com" }
          Action = "sts:AssumeRole"
        }]
      })
    }

    resource "aws_iam_role_policy" "read_bucket" {
      name = "read-one-bucket"
      role = aws_iam_role.app.id
      policy = jsonencode({
        Version = "2012-10-17"
        Statement = [{
          Effect = "Allow"
          Action = ["s3:GetObject"]
          Resource = "arn:aws:s3:::example-learning-bucket/*"
        }]
      })
    }

Add only permissions required by the application. Use variables for account-specific values, review terraform plan and protect state files.

## Section 9: Security best practices

- Prefer IAM Identity Center/federation for human access.
- Use roles and temporary credentials for workloads.
- Avoid long-lived access keys.
- Enable MFA for privileged users.
- Apply least privilege and review unused permissions.
- Use conditions and resource policies carefully.
- Protect root credentials and do not create root access keys.
- Enable CloudTrail and review IAM changes.
- Store application secrets in Secrets Manager or Parameter Store, not Git.
- Separate duties for policy authoring and production approval.

## Section 10: Troubleshooting AccessDenied

Capture the exact principal ARN, action, resource ARN, Region, timestamp and error. Then:
1. Confirm the CLI profile/account with sts get-caller-identity.
2. Inspect identity-based policies.
3. Inspect resource policies and role trust.
4. Check explicit denies in SCPs, permission boundaries and session policies.
5. Check VPC endpoint policy and KMS key policy where relevant.
6. Inspect the CloudTrail event and policy simulator result.
7. Make the smallest safe permission change and test both allowed and denied actions.

## Section 11: Interview questions and answers

**User vs role?** A user is a persistent IAM identity; a role is assumed and provides temporary credentials.

**Trust policy vs permissions policy?** Trust controls who can assume the role; permissions control what the role session can do.

**Does an SCP grant access?** No. It limits the maximum permissions available to principals in member accounts.

**What is least privilege?** Grant only required actions, resources and conditions, then continuously review access.

**How does EC2 get AWS credentials?** Through an attached role/instance profile and temporary credentials provided through instance metadata.

**How do you debug cross-account S3 access?** Check caller identity, role trust, identity policy, bucket policy, KMS key policy, SCPs and conditions.

## Section 12: Hands-on assignments

- Build a read-only role for one S3 bucket.
- Prove write access is denied.
- Create a cross-account role in two sandbox accounts.
- Add a policy condition and test it.
- Investigate a deliberately broken policy using CloudTrail.
- Draw the authorization path for an EC2-to-S3 request.

## Official references

- https://docs.aws.amazon.com/IAM/latest/UserGuide/
- https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html
- https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements.html
- https://docs.aws.amazon.com/cli/latest/reference/iam/
