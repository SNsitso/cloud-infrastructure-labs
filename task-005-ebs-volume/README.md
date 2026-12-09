# Task 005 - EBS Volume

> **Domain:** AWS / EC2 / Block storage
> **Source:** Training lab *(+ personal notes on attaching and protecting volumes, see below)*
> **Key skills:** EBS volumes, volume types (gp3), Availability Zones, tagging

## Objective

Next step of the incremental AWS migration: provision a block storage volume for future workloads.

- name: `devops-volume`
- type: `gp3`
- size: 2 GiB

## Key concepts

- **EBS (Elastic Block Store)** - a network-attached virtual disk for EC2 instances. It is persistent: it lives independently of any instance.
- **Tied to one Availability Zone** - a volume can only be attached to an instance in the **same AZ**. Moving it to another AZ means taking a snapshot and creating a new volume from it in the target AZ.
- **AZ name vs AZ ID** - the console shows `use1-az4 (us-east-1a)`. `us-east-1a` is a name mapped per account; `use1-az4` is the physical zone ID, identical across accounts. AZ IDs are what to compare when coordinating resources between accounts.
- **Volume types:**

| Type | Use case | Notes |
|------|----------|-------|
| `gp3` | General purpose SSD (default choice) | 3,000 IOPS and 125 MiB/s baseline at any size, tunable independently |
| `gp2` | Previous generation | Performance tied to size (3 IOPS per GiB) |
| `io1` / `io2` | Critical databases | Provisioned, guaranteed IOPS; higher cost |
| `st1` / `sc1` | HDD, large sequential workloads | Cannot be a boot volume |

- **GiB vs GB** - 1 GiB = 1024³ bytes, 1 GB = 1000³ bytes. EBS sizes are in GiB.
- **Name = tag** - the volume name is the `Name` tag.
- **States** - `creating` → `available` (not attached, but still billed) → `in-use` (attached).

## Design & approach

Done in the AWS Management Console:

1. Checked the region (`us-east-1`).
2. **EC2 → Elastic Block Store → Volumes → Create volume**.
3. Settings:
   - Volume type: `General Purpose SSD (gp3)`
   - Size: `2` GiB
   - IOPS / Throughput: left at the gp3 baseline (3,000 / 125)
   - Availability Zone: `us-east-1a` (no AZ was required; a future instance would have to be in the same AZ)
   - Snapshot: none (empty volume)
4. Tag: `Name` = `devops-volume`.
5. Created the volume. No instance was launched or attached: the task only asked for the volume.

Equivalent AWS CLI commands (not used in the lab, documented for reference):

```bash
aws ec2 create-volume \
  --availability-zone us-east-1a \
  --volume-type gp3 \
  --size 2 \
  --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=devops-volume}]' \
  --region us-east-1
```

## Verification

Volume details: name `devops-volume`, type `gp3`, size 2 GiB, state **Available**, IOPS 3000, throughput 125, AZ `us-east-1a` (Owner ID masked):

![EBS volume devops-volume created](screenshots/volume-created.png)

CLI check (for environments with AWS CLI access):

```bash
aws ec2 describe-volumes --filters Name=tag:Name,Values=devops-volume --region us-east-1 \
  --query 'Volumes[].[VolumeId,VolumeType,Size,AvailabilityZone,State]' --output table
```

## Issues & fixes

No issues during this task. The main pitfall is forgetting the `Name` tag: without it, the volume has no name and the requirement is not met.

## Personal improvements

**Using the volume later** - attach it to an instance in the same AZ, then prepare it on Linux:

```bash
# AWS side
aws ec2 attach-volume --volume-id <volume-id> --instance-id <instance-id> \
  --device /dev/sdf --region us-east-1

# On the instance (the device may appear as /dev/xvdf or /dev/nvme1n1)
lsblk                                   # identify the new empty disk
sudo mkfs -t xfs /dev/nvme1n1           # create a filesystem (only on a new, empty volume)
sudo mkdir -p /data
sudo mount /dev/nvme1n1 /data
sudo blkid /dev/nvme1n1                 # get the UUID for /etc/fstab
# /etc/fstab: UUID=<uuid>  /data  xfs  defaults,nofail  0  2
```

`nofail` lets the instance boot even if the volume is detached; using the UUID avoids issues when device names change.

**In production I would also:**

- enable **encryption** (KMS), ideally with *EBS encryption by default* at account level;
- schedule **snapshots** with Amazon Data Lifecycle Manager or AWS Backup;
- delete `available` volumes that are no longer used: they keep being billed.

## What I learned

- An EBS volume is persistent and lives in a single AZ; it can only be attached to an instance in that AZ.
- gp3 decouples performance from size, which makes it cheaper and more flexible than gp2.
- Creating a volume is only the AWS side: the OS still needs a filesystem and a mount point.
- An unattached volume still costs money.

## Files

| File | Purpose |
|------|---------|
| `README.md` | This documentation |
| `screenshots/volume-created.png` | Console proof: `devops-volume`, gp3, 2 GiB, Available, us-east-1a (Owner ID masked) |
