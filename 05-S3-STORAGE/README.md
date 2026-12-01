# Amazon S3 — Simple Storage Service

## 1. Learning objectives

Learn object-storage fundamentals, buckets and keys, storage classes, versioning, lifecycle, encryption, access policies, replication, event notifications, CLI operations and a production-oriented static asset workflow.

Prerequisites: AWS account/Region, IAM basics, JSON and command-line basics.

## 2. What is S3?

Amazon Simple Storage Service (S3) is a scalable object-storage service. An object consists of data, a key, metadata and (when enabled) a version ID. A bucket is a container for objects and has a globally unique name within the AWS partition. S3 is not a traditional block disk or POSIX filesystem; applications access objects through APIs.

## 3. Analogy and limitations

A bucket is like a warehouse and an object key is like an address on a shelf. The analogy helps explain naming and retrieval, but S3 is not a folder-based filesystem: prefixes such as images/2026/photo.jpg are key-name conventions, not real directories.

## 4. Why use S3?

Common workloads: backups, logs, static assets, data lakes, software artefacts, media, archives and application uploads.

Benefits include high durability design, multiple storage classes, lifecycle automation, encryption, access controls, event integration and cross-Region replication. Trade-offs include request/data-transfer costs, retrieval latency or fees for some classes, and application changes when moving from filesystem semantics to object APIs.

## 5. Core concepts

- Bucket: top-level container; bucket names are globally unique within a partition.
- Object: payload plus key, metadata, tags and version identifier.
- Key: complete object name; prefixes are naming conventions.
- Region: bucket location; choose close to workload and compliance boundary.
- Versioning: preserves multiple versions and supports recovery from overwrite/deletion.
- Delete marker: logical deletion in a versioned bucket; older versions may remain and incur storage cost.
- Storage classes: S3 Standard, Intelligent-Tiering, Standard-IA, One Zone-IA, Glacier Instant Retrieval, Glacier Flexible Retrieval and Glacier Deep Archive. Select based on access frequency, availability and retrieval needs.
- Lifecycle: transition or expire current/noncurrent versions based on rules.
- Multipart upload: uploads large objects in parts; incomplete uploads should be cleaned up.
- Replication: Same-Region or Cross-Region replication; requires versioning and appropriate permissions/configuration.
- Object Lock: WORM retention controls; plan governance/compliance mode carefully.
- Access Point: named network/access-policy entry point for bucket data.
- Block Public Access: account/bucket controls that prevent public exposure.
- Encryption: SSE-S3, SSE-KMS, or client-side encryption; TLS protects data in transit.

## 6. Architecture and request path

    Application / User
          │ HTTPS + SigV4
          ▼
       S3 endpoint ── IAM evaluation + bucket/access-point policy
          │
          ├── Object data and metadata
          ├── KMS key (when SSE-KMS is selected)
          ├── Event notification → SQS / SNS / Lambda / EventBridge
          └── Replication / Lifecycle / Inventory / Storage Lens

An S3 request is authorised using applicable identity/resource policies, access-point policies, KMS permissions when relevant, and organisation controls. Explicit deny overrides allow.

## 7. Object lifecycle

1. Create a bucket in the intended Region with secure defaults.
2. Application authenticates using an IAM role or federated credentials.
3. Client sends an HTTPS request signed with AWS Signature Version 4.
4. S3 authorises the request and stores/retrieves the object.
5. Versioning, event notifications, replication and lifecycle rules act according to configuration.
6. Metrics, inventory and access logs can support operations and governance.

## 8. Selecting a storage class

- Standard: frequently accessed data and general-purpose workloads.
- Intelligent-Tiering: changing/unknown access patterns; monitoring and optional archive tiers have specific behaviour/charges.
- Standard-IA: infrequently accessed data needing millisecond access; minimum storage duration and retrieval charges apply.
- One Zone-IA: re-creatable infrequent data where single-AZ resilience is acceptable.
- Glacier Instant Retrieval: archive data needing millisecond retrieval.
- Glacier Flexible Retrieval: archive with minutes-to-hours retrieval options.
- Glacier Deep Archive: long-term archive with typically many-hours retrieval.

Check current regional pricing, minimum object sizes/durations, retrieval fees and restore times before choosing.

## 9. Integrations

S3 integrates with IAM, KMS, CloudTrail data events, CloudWatch, EventBridge, Lambda, SQS, SNS, Athena, Glue, Macie, Storage Lens, Backup, CloudFront, ECR and application SDKs.

## 10. Console walkthrough: create a private bucket

1. Open S3 → Create bucket; choose a unique name and correct Region.
2. Keep **Block all public access** enabled.
3. Keep Object Ownership as bucket-owner-enforced unless an explicit legacy ACL use case exists.
4. Enable versioning for data requiring recovery.
5. Enable default encryption (SSE-S3 or SSE-KMS according to requirements).
6. Create the bucket and upload a harmless test file.
7. Review object properties, version history, encryption and permissions.
8. Create a lifecycle rule only after understanding its effect on current and noncurrent versions.
9. Delete test objects and empty the bucket before deleting it; versioned buckets require removing versions and delete markers too.

## 11. AWS CLI

Use a profile/role; do not put access keys in scripts.

    aws s3 mb s3://YOUR-GLOBALLY-UNIQUE-BUCKET --region ap-south-1
    aws s3api get-public-access-block --bucket YOUR-BUCKET
    aws s3 cp ./sample.txt s3://YOUR-BUCKET/lab/sample.txt
    aws s3 ls s3://YOUR-BUCKET/lab/
    aws s3 cp s3://YOUR-BUCKET/lab/sample.txt ./downloaded.txt
    aws s3api head-object --bucket YOUR-BUCKET --key lab/sample.txt
    aws s3api get-bucket-versioning --bucket YOUR-BUCKET

Verify upload with head-object and download/checksum. For production, use explicit encryption, bucket policies, versioning and lifecycle configuration rather than relying on ad-hoc commands.

## 12. SDK example (Python)

    import boto3

    s3 = boto3.client("s3")
    bucket = "YOUR-BUCKET"
    key = "uploads/report.txt"

    s3.upload_file("report.txt", bucket, key)
    response = s3.head_object(Bucket=bucket, Key=key)
    print(response["ContentLength"], response.get("ETag"))

The SDK uses the credential provider chain; prefer workload roles. ETag is not always an MD5 checksum, particularly for multipart or encrypted objects.

## 13. Terraform example

    resource "aws_s3_bucket" "assets" {
      bucket = var.bucket_name
    }

    resource "aws_s3_bucket_public_access_block" "assets" {
      bucket                  = aws_s3_bucket.assets.id
      block_public_acls       = true
      ignore_public_acls      = true
      block_public_policy     = true
      restrict_public_buckets = true
    }

    resource "aws_s3_bucket_versioning" "assets" {
      bucket = aws_s3_bucket.assets.id
      versioning_configuration {
        status = "Enabled"
      }
    }

    resource "aws_s3_bucket_server_side_encryption_configuration" "assets" {
      bucket = aws_s3_bucket.assets.id
      rule {
        apply_server_side_encryption_by_default {
          sse_algorithm = "AES256"
        }
      }
    }

Add lifecycle, logging, replication and policy resources based on requirements. Protect Terraform state and avoid public bucket policies.

## 14. End-to-end project: private user uploads

Build an application that uploads user files to a private bucket using a short-lived presigned URL. The backend authenticates the user, checks allowed file type/size and creates a constrained upload URL. Enable versioning, encryption, lifecycle cleanup and malware scanning workflow. Publish object-created events to a queue and process asynchronously. Serve downloads through authenticated application logic or CloudFront with origin access control.

## 15. Security

- Keep Block Public Access enabled unless a reviewed public-content design requires otherwise.
- Use bucket policies and IAM roles with least privilege; restrict prefixes and actions.
- Enforce TLS using a bucket-policy deny for insecure transport.
- Enable default encryption; grant KMS permissions only to required principals.
- Use versioning and, where needed, Object Lock for recovery/retention.
- Enable CloudTrail data events for sensitive buckets; protect logs from alteration.
- Use Macie or other controls to discover sensitive data.
- Avoid ACLs for new designs; use bucket-owner-enforced ownership.
- Do not put secrets or personal data in object keys if they may appear in logs.

## 16. Monitoring and operations

Monitor request metrics, 4xx/5xx errors, replication latency/failures, storage bytes, object count and lifecycle outcomes. Use S3 Storage Lens for organisation-wide visibility, Inventory for object reporting and CloudTrail data events for object-level audit. Configure alarms for unusual access patterns and failed replication.

## 17. Troubleshooting

1. **AccessDenied:** evaluate identity policy, bucket policy, access point, SCP, permissions boundary, VPC endpoint policy and KMS key policy.
2. **Public access blocked:** inspect account and bucket Block Public Access settings; do not disable them as a shortcut.
3. **Wrong Region/redirect:** check bucket Region and endpoint configuration.
4. **KMS AccessDenied:** caller needs appropriate KMS permissions and key policy must permit use.
5. **Object missing:** verify exact key/case, version ID, lifecycle expiration, delete markers and replication status.
6. **Upload fails for large file:** use multipart upload, check network/timeouts and clean incomplete multipart uploads.
7. **Replication not occurring:** verify versioning on both buckets, replication role, destination permissions, encryption/key permissions and rule filters.
8. **Unexpected cost:** inspect versions, incomplete multipart uploads, retrievals, requests, replication and data transfer.

## 18. Durability, recovery and replication

S3 is designed for high durability, but durability does not replace recovery controls. Enable versioning, replicate critical data to another Region/account when required, protect backup administration, and test restore procedures. Cross-Region replication is asynchronous and does not automatically replicate every existing object unless batch replication is configured. Replication is not a substitute for independent backup against malicious deletion unless retention/immutability controls are added.

## 19. Cost and performance

Choose storage class from measured access patterns. Use lifecycle transitions and expiration carefully, including noncurrent versions and incomplete multipart uploads. Use multipart upload for large objects, parallelism within client limits and CloudFront for frequently downloaded global assets. Review request, retrieval, minimum-duration, KMS request, replication and data-transfer costs.

## 20. Interview questions and answers

**Q1. S3 vs EBS?** S3 is object storage accessed through APIs; EBS is block storage attached to compute instances.

**Q2. Is a prefix a folder?** No. It is part of an object's key; console tools present prefixes as folders.

**Q3. What does versioning do?** It preserves multiple object versions and supports recovery from overwrites and deletes.

**Q4. What is a presigned URL?** A time-limited URL granting a specific signed operation without exposing long-lived credentials.

**Q5. SSE-S3 vs SSE-KMS?** Both encrypt at rest; SSE-KMS integrates with KMS keys and access/audit controls, with additional permissions and possible charges.

**Q6. Does replication copy existing objects?** Standard replication applies to new/updated eligible objects after configuration; use S3 Batch Replication for existing objects.

**Q7. Why is ETag not always MD5?** Multipart upload and encryption can make ETag differ from a simple content MD5.

**Q8. How do you prevent accidental deletion?** Versioning, MFA Delete where supported/appropriate, Object Lock, restrictive policies and protected backup copies.

## 21. Hands-on exercises

- Create a private bucket with versioning and encryption.
- Upload, overwrite and restore an earlier object version.
- Create a lifecycle rule for test objects and inspect transitions/expiration.
- Generate a short-lived presigned download URL using an SDK.
- Configure an S3 event to SQS or Lambda and test duplicate-event-safe processing.
- Build a second bucket and test replication with a dedicated role.

## 22. Production checklist and glossary

Checklist: Block Public Access; bucket-owner-enforced ownership; encryption; TLS-only policy; least privilege; versioning; lifecycle; access logging/audit; replication/backup; cost monitoring; restore test.

Glossary: bucket = container; key = object name; version ID = object revision; SSE = server-side encryption; CRR = cross-Region replication; SRR = same-Region replication; WORM = write once/read many.

Official references: [S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/), [S3 API](https://docs.aws.amazon.com/AmazonS3/latest/API/), [S3 pricing](https://aws.amazon.com/s3/pricing/), [S3 security best practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html).
