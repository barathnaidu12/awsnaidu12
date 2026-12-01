# Amazon S3

## Purpose and model
Amazon Simple Storage Service is object storage. Data is stored as objects in buckets and addressed by keys. It is not a mounted block disk.

## Core features
Buckets, objects, versioning, lifecycle rules, storage classes, replication, event notifications, access points, encryption and Block Public Access.

## Console lab
1. Open S3 → Create bucket; choose a globally unique name and Region.
2. Keep Block Public Access enabled unless a reviewed requirement says otherwise.
3. Enable default encryption and versioning for the lab.
4. Upload a non-sensitive test object.
5. Inspect object properties and version history.
6. Add a lifecycle rule only after understanding transition and retrieval charges.
7. Delete test objects and versions, then delete the bucket.

## CLI
```bash
aws s3 mb s3://YOUR_UNIQUE_BUCKET --region ap-south-1
printf 'hello s3\n' > hello.txt
aws s3 cp hello.txt s3://YOUR_UNIQUE_BUCKET/labs/hello.txt
aws s3 ls s3://YOUR_UNIQUE_BUCKET/labs/
aws s3 cp s3://YOUR_UNIQUE_BUCKET/labs/hello.txt downloaded.txt
```

## Terraform pattern
```hcl
resource "aws_s3_bucket" "lab" {
  bucket = var.unique_bucket_name
}
resource "aws_s3_bucket_public_access_block" "lab" {
  bucket                  = aws_s3_bucket.lab.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
resource "aws_s3_bucket_versioning" "lab" {
  bucket = aws_s3_bucket.lab.id
  versioning_configuration { status = "Enabled" }
}
```

## Security and troubleshooting
Use least-privilege IAM and bucket policies, Block Public Access, encryption, versioning and access logging where appropriate. For AccessDenied inspect caller identity, bucket/object ARN, explicit denies, KMS key policy and organization controls. Watch for versioned-object deletion and incomplete multipart uploads.

Interview: S3 vs EBS/EFS, versioning, lifecycle, storage classes, presigned URLs, consistency and public access controls.

Docs: https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html
