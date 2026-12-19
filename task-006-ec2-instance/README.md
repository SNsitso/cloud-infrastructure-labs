# Task 006 - EC2 Instance

> **Domain:** AWS / EC2 / Compute
> **Source:** Training lab *(+ personal notes on secure access and hardening, see below)*
> **Key skills:** EC2 launch, AMIs, instance types, key pairs, default security group

## Objective

Next step of the incremental AWS migration: launch the first compute instance.

| Requirement | Value |
|-------------|-------|
| Name (`Name` tag) | `xfusion-ec2` |
| AMI | Amazon Linux |
| Instance type | `t3.micro` |
| Key pair | new RSA key pair `xfusion-kp` |
| Security group | the VPC's `default` security group |

This task brings together earlier building blocks: key pairs ([task 001](../task-001-ec2-key-pair/)), security groups ([task 002](../task-002-security-group/)), subnets ([task 003](../task-003-subnet/)) and EBS volumes ([task 005](../task-005-ebs-volume/)).

## Key concepts

- **AMI (Amazon Machine Image)** - the template of the instance: OS and preinstalled software. Amazon Linux 2023 uses `ec2-user` as SSH user and `dnf` as package manager. AMI IDs are **different in every region**.
- **Instance type** - read as family + generation + size: `t3.micro` = burstable family `t`, 3rd generation, 2 vCPU / 1 GiB RAM. Burstable instances earn CPU credits while idle and spend them during peaks (*Credit specification: standard*).
- **The `default` security group** - every VPC has one, and it cannot be deleted:
  - inbound: only traffic from instances that carry **the same security group** (self-reference);
  - outbound: everything allowed.
  - Consequence: **no SSH from the Internet** until a rule is added.
- **Root volume** - the instance boots from an EBS gp3 volume (8 GiB by default), deleted on termination by default.
- **Stop vs terminate** - stop: compute billing stops, EBS storage is still billed, the public IP changes on next start; terminate: the instance is gone for good.

## Design & approach

Done in the AWS Management Console (**EC2 → Instances → Launch instances**, region `us-east-1`):

1. **Name**: `xfusion-ec2`.
2. **AMI**: Quick Start → Amazon Linux 2023 (`al2023-ami-2023.12…-x86_64`).
3. **Instance type**: `t3.micro`.
4. **Key pair**: *Create new key pair* in the wizard → `xfusion-kp`, RSA, `.pem`. The private key was downloaded once and kept outside the repository.
5. **Network settings → Edit**: default VPC, default subnet, then **Select existing security group → `default`**.
   The wizard proposes *Create security group* (`launch-wizard-N`, SSH open to `0.0.0.0/0`) by default: this had to be changed to meet the requirement.
6. **Storage**: default root volume.
7. Launched the instance.

Equivalent AWS CLI commands (not used in the lab, documented for reference):

```bash
# Latest Amazon Linux 2023 AMI, resolved through the public SSM parameter
AMI_ID=$(aws ssm get-parameter --region us-east-1 \
  --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --query 'Parameter.Value' --output text)

aws ec2 create-key-pair --key-name xfusion-kp --key-type rsa --region us-east-1 \
  --query 'KeyMaterial' --output text > xfusion-kp.pem && chmod 400 xfusion-kp.pem

VPC_ID=$(aws ec2 describe-vpcs --filters Name=isDefault,Values=true \
  --query 'Vpcs[0].VpcId' --output text --region us-east-1)
SG_ID=$(aws ec2 describe-security-groups --region us-east-1 \
  --filters Name=group-name,Values=default Name=vpc-id,Values="$VPC_ID" \
  --query 'SecurityGroups[0].GroupId' --output text)

aws ec2 run-instances --region us-east-1 \
  --image-id "$AMI_ID" --instance-type t3.micro \
  --key-name xfusion-kp --security-group-ids "$SG_ID" \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=xfusion-ec2}]'
```

## Verification

**Instance details** - Amazon Linux 2023 AMI and key pair `xfusion-kp` (Owner ID masked):

![Instance details](screenshots/instance-details.png)

**Security** - only the `default` security group is attached. Its inbound rule allows all traffic **from the security group itself** (`sg-…` as source), and its outbound rule allows everything to `0.0.0.0/0` (Owner ID masked):

![Instance security](screenshots/instance-security.png)

CLI check (for environments with AWS CLI access):

```bash
aws ec2 describe-instances --region us-east-1 \
  --filters Name=tag:Name,Values=xfusion-ec2 \
  --query 'Reservations[].Instances[].[InstanceId,State.Name,InstanceType,KeyName,SecurityGroups[0].GroupName,ImageId]' \
  --output table
```

## Issues & fixes

| Problem | Cause | Fix |
|---------|-------|-----|
| Risk of attaching the wrong security group | The launch wizard creates a new `launch-wizard-N` group (SSH open to the world) by default | Switched to *Select existing security group* and picked `default` |

**Expected behavior, not a bug:** with only the `default` security group, `ssh -i xfusion-kp.pem ec2-user@<public-ip>` from a workstation ends in `Connection timed out`. Security groups are allow-only: nothing allows TCP 22 from the Internet, so the packets are silently dropped. There is nothing to "block" - blocking is the absence of an allow rule (explicit deny rules only exist in Network ACLs).

## Personal improvements

**Getting shell access without weakening the setup** - the `default` group was left untouched for the lab; in a real environment I would choose one of:

| Option | What to configure |
|--------|-------------------|
| AWS Systems Manager Session Manager (preferred) | No inbound rule at all; attach an instance profile with the `AmazonSSMManagedInstanceCore` policy, then **Connect → Session Manager** |
| SSH from my workstation only | A dedicated security group with inbound TCP 22 from `<my-ip>/32`, rather than modifying `default` |
| EC2 Instance Connect | Inbound TCP 22 from the EC2 Instance Connect IP range of the region |

**Other hardening I would add in production:**

- enforce **IMDSv2** (token-required instance metadata) to mitigate SSRF attacks;
- enable **termination protection** for important instances;
- encrypt the root volume (EBS encryption by default);
- avoid relying on the `default` security group: create purpose-specific groups so rules stay explicit and auditable.

## What I learned

- An instance is the sum of several building blocks: AMI, instance type, key pair, network (VPC/subnet), security group and EBS storage.
- The `default` security group only allows traffic between its own members: attaching it does not open SSH.
- Security groups have no deny rules; "blocked" simply means "not allowed".
- Always check the wizard's defaults: they do not necessarily match the requirement or good security practice.

## Files

| File | Purpose |
|------|---------|
| `README.md` | This documentation (no private key is published) |
| `screenshots/instance-details.png` | Console proof: Amazon Linux 2023 AMI, key pair `xfusion-kp` (Owner ID masked) |
| `screenshots/instance-security.png` | Console proof: `default` security group and its rules (Owner ID masked) |
