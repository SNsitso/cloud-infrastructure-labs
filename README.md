# Cloud Infrastructure Labs

Hands-on cloud infrastructure exercises, documented as evidence of skill: what I deployed, how I reasoned about the design, how I verified it, and what I learned from the problems along the way.

**Author:** Serge Nyuiadzi - Junior DevOps Engineer / Cloud & Linux Systems Administrator
**Companion repository:** [devops-engineering-labs](https://github.com/SNsitso/devops-engineering-labs)

## Purpose

Each lab starts from a realistic cloud task (networking, compute, storage, IAM, Kubernetes, Infrastructure as Code…). For every task I document:

- **the objective**, restated in my own words;
- **the design and approach**, and why I made each choice;
- **the verification**, with the commands or console checks that prove the result;
- **the problems I hit**, how I fixed them, and what I learned.

Tasks come from a training lab environment unless stated otherwise. Personal improvements that go beyond the original task are clearly marked in each README.

## Skills practiced

| Area | Topics |
|------|--------|
| AWS | VPC, EC2, S3, IAM, RDS, ELB, Auto Scaling, CloudWatch |
| Google Cloud | VPC, Compute Engine, GKE, Cloud Storage, IAM |
| Infrastructure as Code | Terraform (modules, remote state, variables, outputs) |
| Kubernetes | Deployments, Services, Ingress, storage, Helm, GitOps |
| Networking & security | Subnets, routing, security groups / firewall rules, least privilege |
| Reliability & cost | High availability, backups, monitoring, cost awareness |

## Progress

| # | Task | Domain | Key skills | Status |
|---|------|--------|------------|--------|
| 001 | [EC2 key pair](task-001-ec2-key-pair/) | AWS EC2 | Key pairs, SSH authentication, regions | ✅ |
| 002 | [Security group](task-002-security-group/) | AWS EC2 / Network security | Security groups, inbound rules, CIDR, SSH hardening | ✅ |
| 003 | [Subnet in the default VPC](task-003-subnet/) | AWS VPC / Networking | Subnets, CIDR planning, AZs, reserved addresses | ✅ |
| 004 | [S3 bucket versioning](task-004-s3-versioning/) | AWS S3 / Data protection | Versioning, delete markers, object recovery | ✅ |
| 005 | [EBS volume](task-005-ebs-volume/) | AWS EC2 / Block storage | EBS volumes, gp3, Availability Zones, tagging | ✅ |
| 006 | [EC2 instance](task-006-ec2-instance/) | AWS EC2 / Compute | AMIs, instance types, key pairs, default security group | ✅ |
| 007 | [Change instance type](task-007-change-instance-type/) | AWS EC2 / Cost optimization | Right-sizing, stop/start lifecycle, public vs Elastic IP | ✅ |
| 008 | [Stop protection](task-008-stop-protection/) | AWS EC2 / Operational safety | Stop vs termination protection, instance attributes | ✅ |
| 009 | [Termination protection](task-009-termination-protection/) | AWS EC2 / Operational safety | Termination protection, shutdown behavior, guardrails | ✅ |
| 010 | [Associate an Elastic IP](task-010-elastic-ip/) | AWS EC2 / Networking | Elastic IPs, public vs private IP, EIP lifecycle, troubleshooting | ✅ |

Status legend: ✅ completed · 🔄 in progress · 📌 extended into a project

## Featured projects

Selected tasks extended into standalone projects (Terraform deployments, Kubernetes platforms, multi-tier architectures…) will be listed here.

## Repository structure

```
cloud-infrastructure-labs/
├── README.md               # This overview and progress table
└── task-001-<short-name>/
    ├── README.md           # Objective, design, verification, lessons learned
    ├── terraform/ | manifests/ | configs/   # Files actually written and used
    ├── diagram.png         # Architecture diagram for larger deployments
    └── screenshots/        # Only when they add real evidence
```

## Security

No credentials, access keys, private keys, `.env` files, `*.tfvars` with secrets or Terraform state files are ever published. Account IDs, IPs and resource identifiers are sanitized before each commit.
