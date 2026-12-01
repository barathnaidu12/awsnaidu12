# Amazon EBS and EFS — Block and Shared File Storage

## 1. Learning objectives
Choose block vs shared file storage, create encrypted volumes and file systems, mount safely, configure backup, monitor performance and troubleshoot Linux clients. Prerequisites: EC2, Linux filesystems, VPC and IAM.

## 2. Service definitions and selection
Amazon EBS provides persistent block devices for EC2 and selected AWS services. A volume behaves like a disk attached to an instance and is Availability-Zone scoped. Amazon EFS is an elastic managed NFS file system that multiple Linux clients can mount concurrently. Amazon S3 is object storage; it is not a POSIX block device. Use EBS for a database/boot/data disk, EFS for shared POSIX file access, and S3 for objects, backups and static content.

## 3. EBS concepts
Volume types include general-purpose SSD (gp3/gp2), provisioned IOPS SSD (io1/io2) and throughput-oriented HDD (st1/sc1), with availability and use cases varying by Region and instance. Size, IOPS and throughput affect performance and cost. Volumes are AZ-scoped; snapshots are stored regionally and can be copied. Multi-Attach is limited to supported io volumes/instances and requires a cluster-aware filesystem/application.

## 4. Safe EBS console lab
1. Launch a disposable EC2 instance and note its AZ.
2. Create an encrypted gp3 volume in the same AZ.
3. Attach the volume and inspect the device mapping.
4. Confirm the empty device before formatting; formatting the wrong device destroys data.
5. Create a filesystem, mount it and verify persistence.
6. Create a snapshot and inspect status.
7. Detach/delete only after confirming no needed data remains.

Linux commands:
    lsblk -f
    sudo file -s /dev/nvme1n1
    sudo mkfs -t xfs /dev/nvme1n1
    sudo mkdir -p /data
    sudo mount /dev/nvme1n1 /data
    df -hT /data
Use the actual device name from lsblk; NVMe names can differ from console device names. For persistent mounts, use filesystem UUID in /etc/fstab and test with mount -a before reboot.

## 5. EBS snapshots and recovery
Snapshots are incremental point-in-time backups. Create snapshots before risky changes, tag them, define retention and periodically test restore. Restoring a snapshot creates a new volume in a selected AZ. Snapshots do not automatically prove application consistency; quiesce or use application/database-aware backup procedures when required.

CLI:
    aws ec2 describe-volumes
    aws ec2 create-snapshot --volume-id VOL_ID --description "lab backup"
    aws ec2 describe-snapshots --owner-ids self
    aws ec2 create-volume --snapshot-id SNAPSHOT_ID --availability-zone ap-south-1a --volume-type gp3

## 6. EFS architecture and concepts
EFS provides shared NFS access through mount targets in VPC subnets. Clients connect to mount targets using TCP 2049. Plan mount targets across AZs used by clients, security groups, DNS, throughput mode, performance mode, lifecycle/IA policy and backup. Access points can enforce a root directory and POSIX identity for an application.

## 7. EFS lab
1. Create an encrypted EFS file system.
2. Add mount targets in required AZs.
3. Allow NFS TCP 2049 only from the client security group.
4. Install the AWS-recommended EFS mount helper.
5. Mount using TLS and verify access from two authorized Linux clients.
6. Test POSIX permissions and access point behaviour.
7. Remove lab resources after verifying no data is needed.

CLI:
    aws efs describe-file-systems
    aws efs describe-mount-targets --file-system-id EFS_ID
    aws efs describe-access-points --file-system-id EFS_ID

## 8. Terraform patterns
    resource "aws_ebs_volume" "data" {
      availability_zone = var.availability_zone
      size              = 20
      type              = "gp3"
      encrypted         = true
    }
    resource "aws_efs_file_system" "shared" {
      encrypted = true
    }
A complete design needs KMS/key policy, EFS mount targets, mount security groups, access points, backup/lifecycle configuration and tags. Never hardcode secrets in Terraform.

## 9. Security and operations
Encrypt EBS/EFS at rest, use TLS for EFS in transit, scope IAM and security groups, protect snapshots, use backup policies and monitor access. For EBS monitor IOPS, throughput, queue length and burst balance where applicable. For EFS monitor throughput, client connections, percent I/O limits and burst credits where relevant.

## 10. Troubleshooting
- EBS attach fails: check AZ, instance/volume limits, state and supported attachment type.
- Device missing: inspect lsblk, kernel logs, NVMe mapping and instance type.
- Filesystem mount fails: verify filesystem, UUID, permissions and mount options.
- Slow EBS: check volume type, provisioned IOPS/throughput, instance EBS limits and queue depth.
- EFS mount timeout: check mount target, DNS, NFS 2049 security group, routes and client network.
- EFS permission denied: inspect POSIX UID/GID, directory mode and access point identity.
- EFS DNS fails: verify VPC DNS attributes and mount target availability.
- Snapshot restore issue: confirm snapshot state, destination AZ and KMS permissions.

## 11. Cost, interview and exercises
EBS cost includes provisioned GB, performance settings, snapshots and transfer; EFS cost depends on storage class, throughput mode, access patterns and backup. Delete unused volumes/snapshots only after retention review.
Interview: block/file/object; EBS AZ scope; snapshot vs AMI; gp3 vs io2; EFS mount target; access point; IOPS vs throughput; EBS vs instance store.
Exercises: encrypted EBS disk with UUID mount; snapshot/restore; shared EFS mounted from two instances; least-privilege security group; performance alarm.

Official docs: [EBS](https://docs.aws.amazon.com/ebs/latest/userguide/), [EFS](https://docs.aws.amazon.com/efs/latest/ug/), [EBS pricing](https://aws.amazon.com/ebs/pricing/), [EFS pricing](https://aws.amazon.com/efs/pricing/).

## 12. Deeper EBS operational lab: safe discovery and UUID persistence

Run these commands before making changes; device names are examples, not guarantees.

    lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS,SERIAL
    sudo blkid
    findmnt
    sudo dmesg --level=err,warn | tail -50

Only format a device after matching its size and attachment to the intended volume and confirming it contains no required data. For a new disposable device:

    sudo mkfs.xfs /dev/nvme1n1
    sudo mkdir -p /data
    sudo mount /dev/nvme1n1 /data
    sudo blkid /dev/nvme1n1

Add the returned UUID to /etc/fstab using the xfs filesystem type and appropriate options, then validate with sudo mount -a and findmnt /data. Keep a recovery console/session open before editing fstab. Never copy an example UUID into a real host.

### Snapshot restore validation

Record the source volume ID, AZ, filesystem, application consistency method, snapshot ID and restore timestamp. Create a new volume from the snapshot in the destination instance's AZ, attach it, inspect with lsblk and mount read-only first when validating unknown data. Compare expected files/checksums and run application-level recovery checks. A successful snapshot state is not proof that an application can recover.

### EFS client diagnostics

    getent hosts fs-XXXXXXXX.efs.REGION.amazonaws.com
    nc -vz fs-XXXXXXXX.efs.REGION.amazonaws.com 2049
    mount | grep efs
    df -hT
    nfsstat -m

Check DNS resolution, mount-target AZ/subnet, route reachability and security-group ingress from the client security group. Avoid opening NFS to 0.0.0.0/0. For production, use the AWS EFS mount helper with TLS and consider IAM authorization/access points where appropriate.

### Terraform validation gate

    terraform fmt -check -recursive
    terraform init -backend=false
    terraform validate
    terraform plan

These checks validate configuration syntax and provider planning; they do not prove live performance, data durability or restore correctness. Use a dedicated sandbox and review the plan before applying.
