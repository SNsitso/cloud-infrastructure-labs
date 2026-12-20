# Task 008 - EC2 Stop Protection

> **Domain:** AWS / EC2 / Operational safety
> **Source:** Training lab *(+ personal notes on protection limits and guardrails, see below)*
> **Key skills:** Stop protection, termination protection, instance attributes, change safety

## Objective

Protect the instance `xfusion-ec2` (region `us-east-1`) against accidental stops by enabling **stop protection**.

## Key concepts

- **Stop protection** (`disableApiStop`) - when enabled, AWS refuses any *Stop* request coming from the console, the CLI or the API. It must be disabled before the instance can be stopped.
- **Two independent protections:**

| Protection | Blocks | Attribute |
|------------|--------|-----------|
| Stop protection | Stop instance | `disableApiStop` |
| Termination protection | Terminate instance (permanent deletion) | `disableApiTermination` |

  Enabling one does **not** enable the other: with stop protection alone, the instance can still be terminated.
- **No downtime** - the attribute can be changed while the instance is running.
- **What it does not cover:**
  - a shutdown started **from inside the OS** (`sudo shutdown -h now`): the API is not involved. The result then depends on the *instance-initiated shutdown behavior* (`stop` by default, or `terminate`);
  - scheduled AWS maintenance events;
  - Spot instances and instance-store-backed instances (not supported).

## Design & approach

Done in the AWS Management Console (**EC2 → Instances**, region `us-east-1`):

1. Selected `xfusion-ec2`.
2. **Actions → Instance settings → Change stop protection**.
3. Checked **Enable** and saved. The instance kept running.
4. Tested the protection with **Instance state → Stop instance**.

Equivalent AWS CLI commands (not used in the lab, documented for reference):

```bash
ID=$(aws ec2 describe-instances --region us-east-1 \
  --filters Name=tag:Name,Values=xfusion-ec2 \
  --query 'Reservations[0].Instances[0].InstanceId' --output text)

aws ec2 modify-instance-attribute --instance-id "$ID" --disable-api-stop --region us-east-1
# To disable it later: --no-disable-api-stop
```

## Verification

**Details tab** - *Stop protection: Enabled*:

![Stop protection enabled](screenshots/1-stop-protection-enabled.png)

**Functional test** - a *Stop instance* attempt is refused: *"The instance may not be stopped. Modify its 'disableApiStop' instance attribute and try again."*

![Stop attempt refused](screenshots/2-stop-attempt-refused.png)

CLI check (for environments with AWS CLI access):

```bash
aws ec2 describe-instance-attribute --instance-id "$ID" \
  --attribute disableApiStop --region us-east-1
# "DisableApiStop": { "Value": true }
```

## Issues & fixes

No issues during this task.

**Point of attention:** stop protection does not block *Terminate*. Termination is controlled by a separate attribute (`disableApiTermination`), which was still disabled on this instance. A *Terminate* must never be used to test the protection: it would delete the instance.

## Personal improvements

**Full protection for a critical instance:**

```bash
aws ec2 modify-instance-attribute --instance-id "$ID" --disable-api-termination --region us-east-1
aws ec2 modify-instance-attribute --instance-id "$ID" \
  --instance-initiated-shutdown-behavior stop --region us-east-1
```

**Maintenance procedure with protection enabled** (e.g. an instance type change as in [task 007](../task-007-change-instance-type/)):
disable stop protection → stop → change → start → **re-enable** stop protection.

**Guardrails beyond a per-instance flag:**

- IAM policies or **Service Control Policies** (AWS Organizations) denying `ec2:StopInstances` / `ec2:TerminateInstances` on resources tagged `env=prod`;
- **AWS Config** rules to detect production instances without protection;
- Infrastructure as Code: Terraform's `disable_api_stop` / `disable_api_termination` arguments so protection is never forgotten.

## What I learned

- Stop protection and termination protection are two separate settings; checking both matters.
- These protections guard against API calls (console, CLI, SDK), not against a shutdown from the OS.
- A protection changes operations: maintenance procedures must include disabling and re-enabling it.
- Testing a safeguard is the best proof that it works, as long as the test cannot cause damage.

## Files

| File | Purpose |
|------|---------|
| `README.md` | This documentation |
| `screenshots/1-stop-protection-enabled.png` | Console proof: Stop protection = Enabled |
| `screenshots/2-stop-attempt-refused.png` | Console proof: stop attempt refused because of `disableApiStop` |
