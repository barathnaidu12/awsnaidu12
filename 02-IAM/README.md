# AWS Identity and Access Management (IAM)

## Purpose

IAM controls who can access AWS, which actions they can perform, which resources they can access and under what conditions.

## Main components

- User: identity often associated with a person or legacy integration.
- Group: collection of IAM users for permission management.
- Role: assumable identity that issues temporary credentials.
- Policy: JSON permissions document.
- Trust policy: defines who can assume a role.
- Permission boundary: maximum permissions an identity policy can grant.
- SCP: AWS Organizations guardrail for member accounts.

## Authorization evaluation

AWS evaluates applicable identity, resource, session, boundary, organization and service-specific policies. An explicit Deny overrides an Allow. Access is denied by default when no applicable Allow exists.

## Example read-only S3 policy

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:ListBucket"],
    "Resource": "arn:aws:s3:::example-learning-bucket"
  }, {
    "Effect": "Allow",
    "Action": ["s3:GetObject"],
    "Resource": "arn:aws:s3:::example-learning-bucket/*"
  }]
}
```

Replace the example bucket with a resource you control. The bucket ARN and object ARN are different resource scopes.

## Console lab: create a role

1. Open IAM → Roles → Create role.
2. Select the trusted entity appropriate to the workload, such as an AWS service.
3. Choose the use case and attach only required permissions.
4. Name and tag the role.
5. Review its trust relationship and permissions before creating it.
6. Attach the role to the intended workload, such as an EC2 instance profile.
7. Verify allowed actions and test that an unrelated action is denied.

## CLI inspection

```bash
aws sts get-caller-identity
aws iam list-roles --query 'Roles[].RoleName' --output table
aws iam get-role --role-name YOUR_ROLE_NAME
```

## Security practices

Use MFA for privileged humans, temporary credentials, workload roles, least privilege, permission reviews and CloudTrail auditing. Avoid long-lived access keys where possible. Never put secrets in source control.

## Troubleshooting

For AccessDenied, identify the caller with STS, inspect identity and resource policies, check explicit Deny, SCPs, permission boundaries, session policies, trust policy conditions and KMS permissions.

## Interview questions

- User vs role?
- Identity policy vs resource policy?
- What is least privilege?
- What is the difference between a trust policy and a permissions policy?
- Why does explicit Deny win?

## Official references

- https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html
- https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html
- https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html
