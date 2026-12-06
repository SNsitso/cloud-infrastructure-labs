# Task 003 — Subnet in the Default VPC

> **Domain:** AWS / VPC / Networking
> **Source:** Training lab *(+ personal notes on CIDR planning, see below)*
> **Key skills:** VPC subnets, CIDR notation, Availability Zones, AWS reserved addresses

## Objective

Third step of the incremental AWS migration: carve out a dedicated subnet for upcoming workloads.

- name: `xfusion-subnet`
- VPC: default VPC
- region: `us-east-1`
- IPv4 CIDR block: `172.31.100.0/24`

## Key concepts

- **VPC** — an isolated private network in AWS. The default VPC always uses `172.31.0.0/16` (65,536 addresses).
- **Subnet** — a slice of the VPC address range, located in **a single Availability Zone**. Every EC2 instance is launched into a subnet.
- **CIDR size** — `/24` means 24 fixed bits, so 2^(32-24) = **256 addresses** (`172.31.100.0` → `172.31.100.255`).
- **CIDR rules for a subnet** — it must fall inside the VPC range, must not overlap another subnet, and must be between `/16` and `/28`.
- **Why `172.31.100.0/24` is free** — the default VPC has one `/20` subnet per AZ (`172.31.0.0/20`, `172.31.16.0/20`, …). In `us-east-1` (6 AZs) they cover `172.31.0.0` → `172.31.95.255`.
- **5 reserved addresses** — AWS reserves the first four and the last address of every subnet:

| Address | Reserved for |
|---------|--------------|
| `172.31.100.0` | Network address |
| `172.31.100.1` | VPC router |
| `172.31.100.2` | Amazon-provided DNS |
| `172.31.100.3` | Future use |
| `172.31.100.255` | Broadcast (not supported in a VPC, but reserved) |

  → a `/24` subnet gives **251 usable addresses**.
- **Public vs private** — decided by the **route table**, not the name: a subnet is public if its route table sends `0.0.0.0/0` to an Internet Gateway. A new subnet in the default VPC inherits the main route table (which has that route), but unlike default subnets it does **not** auto-assign public IPv4 addresses.

## Design & approach

Done in the AWS Management Console:

1. Checked the region: **US East (N. Virginia) — us-east-1**.
2. Opened **VPC → Subnets → Create subnet** (subnets live in the VPC service, not EC2).
3. Selected the **default VPC** (`172.31.0.0/16`).
4. Subnet settings:
   - Subnet name: `xfusion-subnet` (creates the `Name` tag)
   - Availability Zone: *No preference* — no AZ was required
   - IPv4 VPC CIDR block: `172.31.0.0/16`
   - IPv4 subnet CIDR block: `172.31.100.0/24`
5. Created the subnet.

Equivalent AWS CLI commands (not used in the lab, documented for reference):

```bash
VPC_ID=$(aws ec2 describe-vpcs --filters Name=isDefault,Values=true \
  --query 'Vpcs[0].VpcId' --output text --region us-east-1)

aws ec2 create-subnet \
  --vpc-id "$VPC_ID" \
  --cidr-block 172.31.100.0/24 \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=xfusion-subnet}]' \
  --region us-east-1
```

## Verification

The console confirmed the creation; the subnet `xfusion-subnet` is **Available** with CIDR `172.31.100.0/24`, in a VPC of the `172.31.0.0/16` range, region N. Virginia:

![Subnet xfusion-subnet created](screenshots/subnet-created.png)

CLI check (for environments with AWS CLI access):

```bash
aws ec2 describe-subnets --filters Name=tag:Name,Values=xfusion-subnet --region us-east-1 \
  --query 'Subnets[].[SubnetId,VpcId,CidrBlock,AvailabilityZone,AvailableIpAddressCount]' \
  --output table
```

`AvailableIpAddressCount` is expected to be **251** (256 − 5 reserved).

## Issues & fixes

No issues during this task.

Observation: the VPC ID differs from the one in [task 002](../task-002-security-group/). The training lab provides a fresh temporary AWS account for each task, so each one has its own default VPC.

## Personal improvements

**CIDR planning before creating subnets** — before choosing a block, list what is already used to avoid an overlap error:

```bash
aws ec2 describe-subnets --filters Name=vpc-id,Values="$VPC_ID" --region us-east-1 \
  --query 'Subnets[].[CidrBlock,AvailabilityZone]' --output table
```

In a real environment I would also:

- pin the subnet to an explicit AZ and create a matching subnet in a second AZ for high availability;
- decide explicitly whether it is public or private: associate a dedicated route table (private: no route to the Internet Gateway) rather than relying on the main route table.

## What I learned

- A subnet belongs to exactly one AZ; high availability means several subnets across AZs.
- How to read a CIDR block and check it fits in the VPC without overlapping existing subnets.
- AWS reserves 5 addresses per subnet: a `/24` gives 251 usable IPs, not 256.
- "Public" or "private" is a property of the route table, not of the subnet itself.

## Files

| File | Purpose |
|------|---------|
| `README.md` | This documentation |
| `screenshots/subnet-created.png` | Console proof: `xfusion-subnet`, `172.31.100.0/24`, state Available, region N. Virginia |
