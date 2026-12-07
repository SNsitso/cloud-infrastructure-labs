# Task 002 - Security Group

> **Domain:** AWS / EC2 / Network security
> **Source:** Training lab *(+ personal notes on SSH hardening, see below)*
> **Key skills:** Security groups, inbound rules, CIDR notation, default VPC

## Objective

Second step of the incremental AWS migration: create a security group that the future Nautilus application servers will use.

- name: `xfusion-sg`
- description: `Security group for Nautilus App Servers`
- VPC: default VPC
- inbound rules:

| Type | Protocol | Port | Source |
|------|----------|------|--------|
| HTTP | TCP | 80 | `0.0.0.0/0` |
| SSH | TCP | 22 | `0.0.0.0/0` |

## Key concepts

- **Security group** - a virtual firewall attached to the network interfaces of instances. It only contains **allow** rules: anything not explicitly allowed is denied.
- **Stateful** - when inbound traffic is allowed, the response is automatically allowed back out, without an outbound rule. By default, all outbound traffic is allowed.
- **Scoped to a VPC** - a security group belongs to one VPC and can only be attached to resources in that VPC. Creating it in the wrong VPC would make it unusable for instances in the default VPC.
- **Description is immutable** - it cannot be edited after creation, so it must match the requirement exactly.
- **`0.0.0.0/0`** - every IPv4 address. In the console, the *Anywhere-IPv4* source type fills it in. (*Anywhere* without "IPv4" would also add `::/0` for IPv6, which was not requested.)
- **Security group vs Network ACL** - security groups are stateful and apply at instance level; NACLs are stateless, apply at subnet level and support deny rules.

## Design & approach

Done in the AWS Management Console:

1. Checked the region (`us-east-1`).
2. **EC2 → Network & Security → Security Groups → Create security group**.
3. Basic details: name `xfusion-sg`, description copied exactly, VPC left on the **default** VPC.
4. Inbound rules:
   - `HTTP` (TCP 80 filled automatically), source type *Anywhere-IPv4* → `0.0.0.0/0`
   - `SSH` (TCP 22 filled automatically), source type *Anywhere-IPv4* → `0.0.0.0/0`
5. Outbound rules left at the default (all traffic allowed).
6. Created the security group. The console warned that rules with source `0.0.0.0/0` allow all IP addresses - expected for this lab (see *Personal improvements*).

Equivalent AWS CLI commands (not used in the lab, documented for reference):

```bash
VPC_ID=$(aws ec2 describe-vpcs --filters Name=isDefault,Values=true \
  --query 'Vpcs[0].VpcId' --output text --region us-east-1)

SG_ID=$(aws ec2 create-security-group \
  --group-name xfusion-sg \
  --description "Security group for Nautilus App Servers" \
  --vpc-id "$VPC_ID" --query 'GroupId' --output text --region us-east-1)

aws ec2 authorize-security-group-ingress --group-id "$SG_ID" \
  --protocol tcp --port 80 --cidr 0.0.0.0/0 --region us-east-1
aws ec2 authorize-security-group-ingress --group-id "$SG_ID" \
  --protocol tcp --port 22 --cidr 0.0.0.0/0 --region us-east-1
```

## Verification

**Details tab** - name, exact description, 2 inbound rules and the default outbound rule (account ID masked):

![Security group details](screenshots/sg-details.png)

**Inbound rules tab** - HTTP on TCP 80 and SSH on TCP 22, both from `0.0.0.0/0`:

![Inbound rules](screenshots/sg-inbound-rules.png)

CLI check (for environments with AWS CLI access):

```bash
aws ec2 describe-security-groups --group-names xfusion-sg --region us-east-1 \
  --query 'SecurityGroups[].IpPermissions[].[IpProtocol,FromPort,ToPort,IpRanges[0].CidrIp]' \
  --output table
```

## Issues & fixes

| Problem | Cause | Fix |
|---------|-------|-----|
| Port and source columns not visible in the inbound rules table | Table wider than the browser window | Scrolled horizontally / hid unneeded columns with the ⚙️ table settings |

## Personal improvements

Opening SSH to `0.0.0.0/0` is what the lab required, but it is **not acceptable in production**: port 22 becomes reachable by automated scanners and brute-force attempts from the whole Internet. HTTP open to the world is expected for a public web server; SSH is not.

Safer alternatives, from best to acceptable:

| Option | Security group rule | When to use |
|--------|---------------------|-------------|
| AWS Systems Manager Session Manager | No port 22 rule at all | Preferred on AWS: no open port, IAM-based access, session logging |
| Bastion host | Source = bastion's security group | Access to private instances through a single entry point |
| Corporate IP range / VPN | Source = `<corporate-cidr>` | Team with fixed egress addresses |
| My IP | Source = `<my-ip>/32` | Personal testing; must be updated if the IP changes |

## What I learned

- Security groups are allow-only and stateful: no need for outbound rules to answer allowed inbound traffic.
- A security group is tied to one VPC - checking the VPC matters as much as checking the region.
- The description cannot be changed after creation.
- `0.0.0.0/0` is fine for a public web port, but SSH should be restricted or replaced by Session Manager.

## Files

| File | Purpose |
|------|---------|
| `README.md` | This documentation |
| `screenshots/sg-details.png` | Console proof: name, description, rule counts (account ID masked) |
| `screenshots/sg-inbound-rules.png` | Console proof: HTTP 80 and SSH 22 inbound rules from `0.0.0.0/0` |
