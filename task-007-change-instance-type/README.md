# Task 007 - Change an EC2 Instance Type

> **Domain:** AWS / EC2 / Cost optimization
> **Source:** Training lab *(+ personal notes on right-sizing and stable addressing, see below)*
> **Key skills:** Right-sizing, instance lifecycle (stop/start), instance types, public vs Elastic IP

## Objective

The instance `datacenter-ec2` was found to be underutilized. Reduce its size to cut costs:

- change the instance type from `t3.micro` to `t3.nano`;
- make sure the instance is **running** again after the change;
- wait for the status checks to complete before touching the instance.

## Key concepts

- **Right-sizing** - matching the instance size to its actual usage. `t3.nano` (2 vCPU, 0.5 GiB RAM) costs about half of `t3.micro` (2 vCPU, 1 GiB RAM).
- **The instance must be stopped** - the type of an EBS-backed instance cannot be changed while it runs. The cycle is **Stop → Change instance type → Start**, with a short service interruption.
- **Stop, not terminate** - stop keeps the instance and its volumes; terminate deletes it permanently.
- **What a stop/start changes:**

| Kept | Changed |
|------|---------|
| Instance ID, private IP, EBS volumes and data | Public IP (unless an Elastic IP is attached), possibly the underlying physical host |

- **Why wait for the status checks** - stopping an instance still *Initializing* can interrupt its first boot (cloud-init installs the SSH key and configures the system).
- **Status checks** - *System* (AWS hardware), *Instance* (OS reachability) and *Attached EBS* (attached volumes reachable and working): the console shows **3/3 checks passed**.
- **Compatibility** - staying in the same family (`t3`) means same architecture (x86_64), Nitro virtualization and drivers: no compatibility risk. Switching to Graviton (`t4g`, arm64) would require an arm64 AMI.

## Design & approach

Done in the AWS Management Console (**EC2 → Instances**, region `us-east-1`):

1. Selected `datacenter-ec2` and checked the status checks were passed (no *Initializing*).
2. **Instance state → Stop instance**, then waited for **Stopped**.
3. **Actions → Instance settings → Change instance type** → `t3.nano` → **Apply** (the option is only available once the instance is fully stopped).
4. **Instance state → Start instance**, then waited for **Running** and the status checks.

Equivalent AWS CLI commands (not used in the lab, documented for reference):

```bash
ID=$(aws ec2 describe-instances --region us-east-1 \
  --filters Name=tag:Name,Values=datacenter-ec2 \
  --query 'Reservations[0].Instances[0].InstanceId' --output text)

aws ec2 wait instance-status-ok --instance-ids "$ID" --region us-east-1   # status checks done
aws ec2 stop-instances --instance-ids "$ID" --region us-east-1
aws ec2 wait instance-stopped --instance-ids "$ID" --region us-east-1

aws ec2 modify-instance-attribute --instance-id "$ID" \
  --instance-type '{"Value": "t3.nano"}' --region us-east-1

aws ec2 start-instances --instance-ids "$ID" --region us-east-1
aws ec2 wait instance-running --instance-ids "$ID" --region us-east-1
```

## Verification

**1. Before** - `t3.micro`, running, status checks passed:

![Before: t3.micro running](screenshots/1-before-t3-micro-running.png)

**2. Stopped** - required before changing the type:

![Instance stopped](screenshots/2-stopped.png)

**3. After** - same instance ID, now `t3.nano`, **Running**, **3/3 checks passed**:

![After: t3.nano running](screenshots/3-after-t3-nano-running.png)

CLI check (for environments with AWS CLI access):

```bash
aws ec2 describe-instances --instance-ids "$ID" --region us-east-1 \
  --query 'Reservations[].Instances[].[InstanceType,State.Name,PublicIpAddress]' --output table
```

## Issues & fixes

No issues during this task.

Observation: the **public IP changed** after the stop/start. The auto-assigned public IP comes from an AWS pool: it is released on stop and a new one is assigned on start. The private IP did not change (it belongs to the network interface). A simple reboot would have kept the public IP.

## Personal improvements

**Deciding to right-size, not guessing** - before downsizing in production, I would check:

- **CloudWatch** `CPUUtilization` and CPU credit balance over several weeks;
- **memory usage** (requires the CloudWatch agent): `t3.nano` has only 0.5 GiB of RAM;
- **AWS Compute Optimizer** recommendations.

**Keeping a stable address across stop/start:**

| Solution | When to use |
|----------|-------------|
| Application Load Balancer + Route 53 DNS name | Preferred for a web service: clients use a stable name, instances behind it can change, scale or be replaced |
| Elastic IP | A single server that needs a fixed IP (e.g. allow-listed by a partner). Billed even when associated, tied to one instance at a time |

**Reducing downtime** - in production, run several instances behind a load balancer and change them one at a time (rolling change), or update the Auto Scaling group's launch template.

## What I learned

- Changing an instance type requires a stop/start: plan it as a short maintenance window.
- A stop/start keeps the instance ID, private IP and data, but changes the public IP.
- Right-sizing is a cost decision that should be based on metrics, especially memory.
- A stable endpoint is better provided by a load balancer and DNS than by tying clients to one IP.

## Files

| File | Purpose |
|------|---------|
| `README.md` | This documentation |
| `screenshots/1-before-t3-micro-running.png` | Console proof: `t3.micro`, running, checks passed |
| `screenshots/2-stopped.png` | Console proof: instance stopped before the change |
| `screenshots/3-after-t3-nano-running.png` | Console proof: `t3.nano`, running, 3/3 checks passed |
