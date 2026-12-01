# EBS and EFS Storage

## Amazon EBS
Elastic Block Store provides persistent block volumes for EC2. Volumes are AZ-scoped; snapshots are stored regionally and can be used for backup/copy workflows.

### Lab
1. Create an encrypted gp3 volume in the same AZ as a disposable EC2 instance.
2. Attach it, inspect the device name in the OS, create a filesystem and mount it.
3. Write test data and verify persistence after a reboot.
4. Create a snapshot, inspect it, then delete lab resources carefully.

```bash
lsblk
sudo file -s /dev/nvme1n1
sudo mkfs -t xfs /dev/nvme1n1
sudo mkdir -p /data
sudo mount /dev/nvme1n1 /data
df -h
```
Confirm the actual device before formatting; formatting the wrong disk destroys data.

## Amazon EFS
EFS is managed NFS file storage that can be mounted concurrently by supported clients across AZs. It is useful for shared POSIX-style files, not a replacement for every database or object-storage workload.

### Lab
Create an EFS file system, mount targets in required AZs, configure mount-target security groups for NFS TCP 2049 only from approved client security groups, then mount from Linux using the recommended EFS mount helper. Test shared file visibility and delete the file system after use.

## CLI
```bash
aws ec2 describe-volumes
aws ec2 describe-snapshots --owner-ids self
aws efs describe-file-systems
aws efs describe-mount-targets --file-system-id fs-xxxxxxxx
```

## Security and operations
Encrypt at rest, control network access, use IAM authorization/access points where suitable, manage backups, monitor free space and throughput/performance modes, and test restore procedures. EBS troubleshooting includes AZ mismatch, device mapping, filesystem and mount issues. EFS troubleshooting includes DNS, mount targets, NFS SG rules and client helper.

Interview: block vs file vs object storage; EBS AZ scope; snapshot semantics; EFS mount targets; throughput/performance modes.

Docs: https://docs.aws.amazon.com/ebs/latest/userguide/what-is-ebs.html and https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html
