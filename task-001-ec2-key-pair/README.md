# Task 001 — EC2 Key Pair

> **Domain:** AWS / EC2 / Access management
> **Source:** Training lab *(+ personal notes on key handling, see below)*
> **Key skills:** EC2 key pairs, SSH key-based authentication, AWS regions

## Objective

As a first step of an incremental migration to AWS, create an EC2 key pair that future instances will use for SSH access:

- name: `datacenter-kp`
- type: `RSA`
- region: `us-east-1` only

Key pairs are the standard way to log into EC2 Linux instances: no password travels over the network, and access can be revoked by replacing the key.

## Key concepts

- **Key pair** — AWS stores the **public key**; when an instance is launched with this key pair, the public key is written to `~/.ssh/authorized_keys` of the default user. The **private key** stays with me and proves my identity during the SSH handshake.
- **One-time download** — AWS does not keep the private key. It is downloaded once at creation; if it is lost, it cannot be recovered and a new key pair must be created.
- **RSA vs ED25519** — RSA is the most widely compatible type and is required for Windows instances (used to decrypt the administrator password). ED25519 is shorter and more modern, but the task required RSA.
- **Regional resource** — a key pair exists only in the region where it was created. The same key pair created in another region would not be visible in `us-east-1`.

## Design & approach

Done in the AWS Management Console:

1. Checked that the selected region was **US East (N. Virginia) — us-east-1** *before* creating anything, because key pairs are regional.
2. Opened **EC2 → Network & Security → Key Pairs → Create key pair**.
3. Set:
   - Name: `datacenter-kp`
   - Key pair type: `RSA`
   - Private key file format: `.pem` (OpenSSH format, usable directly with `ssh -i`)
4. Created the key pair; the browser downloaded `datacenter-kp.pem`.

Equivalent AWS CLI command (not used in the lab, documented for reference):

```bash
aws ec2 create-key-pair \
  --key-name datacenter-kp \
  --key-type rsa \
  --key-format pem \
  --region us-east-1 \
  --query 'KeyMaterial' --output text > datacenter-kp.pem
```

## Verification

In **EC2 → Key Pairs** (region `us-east-1`), the key pair `datacenter-kp` is listed with type `rsa`, and the console displayed *"Successfully created key pair"*.

![Key pair datacenter-kp created with type rsa](screenshots/key-pair-created.png)

CLI check (for environments with AWS CLI access):

```bash
aws ec2 describe-key-pairs --key-names datacenter-kp --region us-east-1 \
  --query 'KeyPairs[].[KeyName,KeyType]' --output table
```

## Issues & fixes

No issues during this task. The main risk is creating the key pair in the wrong region — checked first.

## Personal improvements

How the private key should be handled once downloaded:

```bash
chmod 400 datacenter-kp.pem          # read-only, owner only
ssh -i datacenter-kp.pem ec2-user@<instance-public-ip>
```

- `chmod 400` is required: SSH refuses a private key readable by other users (`UNPROTECTED PRIVATE KEY FILE`).
- The `.pem` file is kept **outside** this repository, and `*.pem` is blocked by `.gitignore`.

## What I learned

- AWS only keeps the public key; the private key is my responsibility from the moment it is downloaded.
- Always confirm the region before creating a resource: key pairs, like most EC2 resources, are regional.
- SSH enforces strict permissions on private keys.

## Files

| File | Purpose |
|------|---------|
| `README.md` | This documentation (no private key is published) |
| `screenshots/key-pair-created.png` | Console proof: `datacenter-kp` created with type `rsa` |
