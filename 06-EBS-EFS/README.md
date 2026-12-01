# EBS and EFS Storage

## Service selection
Amazon EBS provides block volumes for EC2. Amazon EFS provides an elastic managed NFS file system that multiple Linux clients can mount. S3 is object storage and solves a different problem.

## EBS concepts and lab
EBS volumes are AZ-scoped and attach to compatible EC2 instances. Volume families address general-purpose SSD, provisioned IOPS SSD and throughput-oriented workloads. Snapshots provide point-in-time backups. Encryption uses KMS.

1. Create a small encrypted gp3 volume in the same AZ as a test EC2 instance.
2. Attach it and inspect devices with lsblk.
3. Verify the new empty device before formatting; formatting the wrong device destroys data.
4. Create a filesystem, mount it and test a UUID-based fstab entry.
5. Create a snapshot and verify it is visible.

~~~bash
lsblk -f
sudo file -s /dev/nvme1n1
sudo mkfs -t xfs /dev/nvme1n1
sudo mkdir -p /data
sudo mount /dev/nvme1n1 /data
df -hT /data
aws ec2 describe-volumes
aws ec2 describe-snapshots --owner-ids self
~~~

## EFS concepts and lab
EFS uses mount targets in VPC subnets and security groups to permit NFS on TCP 2049. Create mount targets in required AZs, encrypt at rest and in transit, and consider access points for application-specific paths and identities.

1. Create an encrypted EFS file system.
2. Add mount targets in the AZs where clients run.
3. Allow NFS only from the client security group.
4. Mount using the AWS-recommended EFS mount helper with TLS.
5. Verify concurrent access from two authorized Linux instances.

~~~bash
aws efs describe-file-systems
aws efs describe-mount-targets --file-system-id "$EFS_ID"
~~~

## Terraform starter
~~~hcl
resource "aws_ebs_volume" "data" {
  availability_zone = var.availability_zone
  size              = 20
  type              = "gp3"
  encrypted         = true
}

resource "aws_efs_file_system" "shared" {
  encrypted = true
}
~~~
A complete implementation also needs KMS, mount targets, security groups, backup and lifecycle configuration.

## Security, monitoring and troubleshooting
Use encryption, least-privilege IAM, restrictive network rules and tested restores. Monitor EBS IOPS, throughput and queue depth; monitor EFS throughput and client connections. Troubleshoot AZ mismatch, device naming, filesystem errors, NFS rules, DNS, mount helper, POSIX permissions and mount-target routing.

## Interview checkpoints
Compare block/file/object storage, EBS vs instance store, EFS vs FSx, snapshots vs AMIs, IOPS vs throughput, AZ scope and encryption. Build an encrypted EBS data disk and shared EFS mount used by two instances.
