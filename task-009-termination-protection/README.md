# Task 009 - EC2 Termination Protection

> **Domain:** AWS / EC2 / Operational safety
> **Source:** Training lab *(+ personal notes on protection limits and guardrails, see below)*
> **Key skills:** Termination protection, shutdown behavior, instance attributes, change safety

## Objective

The instance `xfusion-ec2` (region `us-east-1`) was created without termination protection. Enable it so the instance cannot be deleted by mistake.

## Key concepts

- **Termination protection** (`disableApiTermination`) - when enabled, AWS refuses any *Terminate* request coming from the console, the CLI or the API.
- **Why it matters** - terminating an instance deletes it permanently, and by default its root EBS volume too (*Delete on termination = Yes*).
- **Companion of stop protection** ([task 008](../task-008-stop-protection/)):

| | Stop protection | Termination protection |
|-|-----------------|------------------------|
| Blocks | Stop | Terminate (deletion) |
| Attribute | `disableApiStop` | `disableApiTermination` |
| Can be changed while running | Yes | Yes |

  The two settings are independent: a critical instance usually needs both.
- **What it does not cover:**
  - a shutdown from **inside the OS** (`sudo shutdown -h now`) when the **shutdown behavior** is set to `terminate`: the instance is deleted despite the protection;
  - instances removed by an **Auto Scaling group** (it ignores this flag; *instance scale-in protection* is the equivalent);
  - **Spot** interruptions.

## Design & approach

Done in the AWS Management Console (**EC2 → Instances**, region `us-east-1`):

1. Selected `xfusion-ec2`.
2. **Actions → Instance settings → Change termination protection**.
3. Checked **Enable** and saved. The instance kept running.

The protection was verified through the instance attribute, **not** by attempting a *Terminate*: if the setting had not been applied, such a test would have deleted the instance.

Equivalent AWS CLI commands (not used in the lab, documented for reference):

```bash
ID=$(aws ec2 describe-instances --region us-east-1 \
  --filters Name=tag:Name,Values=xfusion-ec2 \
  --query 'Reservations[0].Instances[0].InstanceId' --output text)

aws ec2 modify-instance-attribute --instance-id "$ID" --disable-api-termination --region us-east-1
# To disable it later: --no-disable-api-termination
```

## Verification

Confirmation banner (*"Successfully enabled termination protection… The instance can't be deleted"*), instance still **Running** with 2/2 checks passed, and **Termination protection: Enabled** in the details. *Stop protection* stays *Disabled*, showing that the two settings are independent:

![Termination protection enabled](screenshots/termination-protection-enabled.png)

CLI check (for environments with AWS CLI access):

```bash
aws ec2 describe-instance-attribute --instance-id "$ID" \
  --attribute disableApiTermination --region us-east-1
# "DisableApiTermination": { "Value": true }
```

## Issues & fixes

No issues during this task.

**Point of attention:** termination protection only covers API calls. If the instance's shutdown behavior is `terminate`, a `shutdown` command run inside the OS deletes the instance anyway. The setting is in **Actions → Instance settings → Change shutdown behavior** and should be `Stop` for a protected instance.

## Personal improvements

**Full protection for a critical instance:**

```bash
aws ec2 modify-instance-attribute --instance-id "$ID" --disable-api-stop --region us-east-1
aws ec2 modify-instance-attribute --instance-id "$ID" \
  --instance-initiated-shutdown-behavior stop --region us-east-1
aws ec2 describe-instance-attribute --instance-id "$ID" \
  --attribute instanceInitiatedShutdownBehavior --region us-east-1
```

**Protecting the data, not only the instance:**

- set the root volume's *Delete on termination* to `false` for instances whose data must survive;
- take regular **snapshots** (Amazon Data Lifecycle Manager or AWS Backup).

**Guardrails at scale:**

- IAM policies or **Service Control Policies** denying `ec2:TerminateInstances` on resources tagged `env=prod`;
- an **AWS Config** rule to detect production instances without termination protection;
- `disable_api_termination = true` in Terraform so the protection is part of the code;
- for Auto Scaling groups: **instance scale-in protection** instead of termination protection.

## What I learned

- Termination protection is the key safeguard against losing an instance, and it is independent from stop protection.
- It only blocks API calls: the shutdown behavior must also be checked.
- A protection that could cause damage if missing must be verified through its attribute, not by a destructive test.
- In production, protections are best enforced by policy and code rather than per-instance checkboxes.

## Files

| File | Purpose |
|------|---------|
| `README.md` | This documentation |
| `screenshots/termination-protection-enabled.png` | Console proof: confirmation banner, instance running, Termination protection = Enabled |
