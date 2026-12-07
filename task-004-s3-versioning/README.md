# Task 004 - S3 Bucket Versioning

> **Domain:** AWS / S3 / Data protection
> **Source:** Training lab *(+ personal notes on recovery and cost control, see below)*
> **Key skills:** S3 versioning, delete markers, object recovery, lifecycle rules

## Objective

Protect the data of an existing S3 bucket against accidental deletion or overwrite by enabling **versioning** on `nautilus-s3-123717765-389464`.

## Key concepts

- **Versioning** - S3 keeps every version of an object, each with its own `VersionId`. Overwriting a file creates a new version; the previous one stays available.
- **Delete marker** - with versioning enabled, a simple delete does not destroy anything: S3 adds a delete marker that hides the object. Removing the marker makes the object visible again.
- **Three bucket states:**

| State | Meaning |
|-------|---------|
| Unversioned | Default state, versioning never enabled |
| Enabled | Every write and delete keeps previous versions |
| Suspended | New writes are no longer versioned; existing versions are kept |

  Once enabled, a bucket can **never return to Unversioned**, only be suspended.
- **Cost** - every version is stored and billed. Versioning should be paired with a lifecycle rule that expires old versions.

## Design & approach

Done in the AWS Management Console:

1. Opened **S3 → Buckets → `nautilus-s3-123717765-389464`** (region `us-east-1`).
2. **Properties** tab → **Bucket Versioning** → **Edit**.
3. Selected **Enable** and saved. MFA Delete was left disabled (not required by the task).

Equivalent AWS CLI commands (not used in the lab, documented for reference):

```bash
aws s3api put-bucket-versioning \
  --bucket nautilus-s3-123717765-389464 \
  --versioning-configuration Status=Enabled
```

## Verification

The **Bucket Versioning** block shows **Enabled** (lab username masked):

![Bucket versioning enabled](screenshots/versioning-enabled.png)

CLI check (for environments with AWS CLI access):

```bash
aws s3api get-bucket-versioning --bucket nautilus-s3-123717765-389464
# {
#     "Status": "Enabled"
# }
```

## Issues & fixes

No issues during this task.

## Personal improvements

**How to recover an object** - the reason versioning exists:

| Situation | Recovery in the console | CLI |
|-----------|-------------------------|-----|
| File deleted by mistake | **Objects** → enable **Show versions** → delete the *Delete marker* | `aws s3api delete-object --bucket <bucket> --key <key> --version-id <delete-marker-id>` |
| File overwritten | **Show versions** → download the previous version, or copy it over the current one | `aws s3api copy-object --bucket <bucket> --key <key> --copy-source <bucket>/<key>?versionId=<old-version-id>` |

List every version and delete marker of an object:

```bash
aws s3api list-object-versions --bucket <bucket> --prefix <key>
```

**In production I would add:**

- a **lifecycle rule** expiring noncurrent versions after N days, to keep storage costs under control;
- **MFA Delete** (root account, CLI only) to require an MFA code before permanently deleting a version;
- **Cross-Region Replication** (which requires versioning) or **AWS Backup** for protection against a regional outage;
- **Object Lock** when data must be immutable (compliance, ransomware protection).

## What I learned

- Versioning turns a delete into a reversible action: the object is hidden by a delete marker, not destroyed.
- Versioning can be suspended but never fully disabled once enabled.
- Versioning is not a backup on its own: it protects against human error, not against losing the bucket or the region.
- Keeping every version has a cost, managed with lifecycle rules.

## Files

| File | Purpose |
|------|---------|
| `README.md` | This documentation |
| `screenshots/versioning-enabled.png` | Console proof: Bucket Versioning = Enabled, region us-east-1 (username masked) |
