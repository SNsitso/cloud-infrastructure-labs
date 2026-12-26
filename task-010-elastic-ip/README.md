# Task 010 - Associate an Elastic IP with an EC2 Instance

> **Domain:** AWS / EC2 / Networking
> **Source:** Training lab *(+ personal notes on EIP lifecycle and cost, see below)*
> **Key skills:** Elastic IPs, public vs private addressing, EIP lifecycle, troubleshooting a lab environment

## Objective

Give the instance `devops-ec2` (region `us-east-1`) a stable public address by associating the existing Elastic IP `devops-ec2-eip` with it.

This puts into practice the point raised in [task 007](../task-007-change-instance-type/): an auto-assigned public IP changes on every stop/start, an Elastic IP does not.

## Key concepts

- **Elastic IP (EIP)** - a public IPv4 address reserved in the account. It stays the same until it is released, including across stop/start of the instance.
- **EIP lifecycle:**

| Action | Effect |
|--------|--------|
| Allocate | Reserve the address in the account (done beforehand by the lab) |
| **Associate** | Attach it to an instance or a network interface (this task) |
| Disassociate | Detach it; the address stays reserved (and billed) |
| Release | Give it back to AWS: permanent, the address is lost |

- **What happens on association:**
  - the instance's **auto-assigned public IP is replaced** and permanently released (the console then shows *Auto-assigned IP address: -*);
  - the **public DNS name** changes to match the EIP (`ec2-<eip>.compute-1.amazonaws.com`);
  - the **private IP does not change**: AWS translates the EIP to it (1:1 NAT).
- **On disassociation** - the instance does **not** get its old public IP back: it receives a new one if its subnet auto-assigns public IPs, otherwise none.
- **Regional** - an EIP can only be associated with a resource in its own region.
- **Cost** - public IPv4 addresses are billed hourly, whether associated or not. An unused EIP is pure waste.

## Design & approach

Done in the AWS Management Console (region `us-east-1`):

1. **EC2 → Network & Security → Elastic IPs**, selected `devops-ec2-eip`.
2. **Actions → Associate Elastic IP address**:
   - Resource type: `Instance`
   - Instance: `devops-ec2`
   - Private IP address: the instance's primary private IP (default)
   - *Allow this Elastic IP address to be reassociated*: left unchecked, so an EIP already in use elsewhere could not be taken over by mistake.
3. **Associate**.

Equivalent AWS CLI commands (not used in the lab, documented for reference):

```bash
INSTANCE_ID=$(aws ec2 describe-instances --region us-east-1 \
  --filters Name=tag:Name,Values=devops-ec2 \
  --query 'Reservations[0].Instances[0].InstanceId' --output text)

ALLOC_ID=$(aws ec2 describe-addresses --region us-east-1 \
  --filters Name=tag:Name,Values=devops-ec2-eip \
  --query 'Addresses[0].AllocationId' --output text)

aws ec2 associate-address --instance-id "$INSTANCE_ID" --allocation-id "$ALLOC_ID" --region us-east-1
```

## Verification

Public IP addresses are partially masked (`54.146.x.x`) as a publication good practice; private addresses (`172.31.x.x`) are not routable from the Internet and are left visible.

**Elastic IP side** - confirmation banner, and the EIP `devops-ec2-eip` shows the instance in *Associated instance ID* with an *Association ID*:

![Elastic IP associated](screenshots/1-eip-associated.png)

**Instance side** - `devops-ec2` is running; its *Public IPv4 address* and *Public DNS* now match the EIP, *Elastic IP addresses* lists `devops-ec2-eip`, and *Auto-assigned IP address* is empty:

![Instance public IP is the Elastic IP](screenshots/2-instance-public-ip.png)

CLI check (for environments with AWS CLI access):

```bash
aws ec2 describe-addresses --allocation-ids "$ALLOC_ID" --region us-east-1 \
  --query 'Addresses[].[PublicIp,InstanceId,AssociationId,PrivateIpAddress]' --output table
```

## Issues & fixes

| Problem | Cause | Fix |
|---------|-------|-----|
| No Elastic IP listed in `us-east-1`, although the instance existed | Lab environment provisioning issue (the expected EIP was not created) | Ruled out the usual causes first (region, page, filters, provisioning delay), then restarted the lab |
| An EIP allocated manually as a workaround could not be associated (*"allocation ID does not exist"*) and disappeared | The lab environment removes resources it did not create | Did not insist on the workaround; restarted the lab until the environment was provisioned correctly, then associated the lab's own EIP |

## Personal improvements

**Managing EIPs cleanly:**

```bash
# Detach without losing the address
aws ec2 disassociate-address --association-id <association-id> --region us-east-1
# Give the address back (permanent)
aws ec2 release-address --allocation-id <allocation-id> --region us-east-1
# Find unused EIPs (cost leak)
aws ec2 describe-addresses --region us-east-1 \
  --query 'Addresses[?AssociationId==null].[PublicIp,AllocationId]' --output table
```

**When to use an EIP, and when not to:**

| Need | Preferred solution |
|------|--------------------|
| A single server with a fixed IP (allow-listed by a partner, DNS A record) | Elastic IP |
| A web service that scales or must survive instance replacement | Application Load Balancer + Route 53 DNS name |
| Outbound traffic from private instances with a fixed source IP | NAT Gateway (with its own EIP) |

## What I learned

- An EIP replaces the instance's auto-assigned public IP; the old address is gone for good.
- Associating an EIP changes the public IP and public DNS, never the private IP.
- An EIP costs money even when unused: release what is not needed.
- When a lab resource is missing, rule out the usual causes methodically (region, page, filters, timing) before concluding the environment is at fault.

## Files

| File | Purpose |
|------|---------|
| `README.md` | This documentation |
| `screenshots/1-eip-associated.png` | Console proof: EIP `devops-ec2-eip` associated with the instance (public IP partially masked) |
| `screenshots/2-instance-public-ip.png` | Console proof: instance public IP and DNS match the EIP (public IP partially masked) |
