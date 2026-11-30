---
title: "Blog 2"
date: 2026-11-17
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# WHAT IS TERRAFORM? WHY DOES AWS USE TERRAFORM TO DEPLOY S3 FILES?

Inspired by an AWS Storage Blog article on deploying **Amazon S3 Files with Terraform**, this blog answers two common questions for cloud learners: what Terraform actually is, and why engineers rely on Infrastructure as Code (IaC) instead of clicking through the AWS Management Console manually when provisioning complex storage architectures.

Key points to know:

* **What is Terraform?** An open-source Infrastructure as Code (IaC) tool created by HashiCorp that lets you define, provision, and manage cloud resources using declarative configuration files, making infrastructure version-controlled, repeatable, and reviewable.
* **Why use Terraform for Amazon S3 Files?** Provisioning S3 Files in production involves many interdependent components (VPC networking, multi-AZ mount targets, access points, KMS keys, IAM policies, and monitoring). Automating them with Terraform eliminates manual configuration drift across dev, staging, and production environments.
* **Multi-AZ Network & High Availability:** The reference architecture deploys S3 Files Mount Targets (NFS v4.1+ over TCP port 2049) across private subnets in multiple Availability Zones (AZ A and AZ B).
* **Flexible Compute Integration:** Supports mounting the S3 file system directly from **Amazon EC2** (root mount) as well as from **Amazon ECS (Fargate)** and **AWS Lambda** via **S3 Files Access Points** scoped to specific directories (e.g., `/app-data`) with fixed POSIX UID/GID identities.
* **Built-in Security & Observability:** Integrates end-to-end encryption with **AWS KMS**, least-privilege access control via **AWS IAM Policies**, bidirectional synchronization with a General Purpose **Amazon S3 Bucket**, and health/connectivity monitoring through **Amazon CloudWatch**.

Using Terraform to codify the entire Amazon S3 Files stack ensures consistent security baselines, faster environment rollouts, and safer infrastructure changes over time.

![Blog 2 - Terraform and Amazon S3 Files](/images/3-BlogsPosted/blog2.jpg)

**Link:** [AWS Study Group VN - Facebook Post](https://www.facebook.com/share/p/1DXd6NJGTb/)

**Guide / Reference:**
* [AWS Storage Blog](https://aws.amazon.com/blogs/storage/)
* [HashiCorp Terraform Documentation](https://developer.hashicorp.com/terraform/docs)
