---
title: "Blog 3"
date: 2026-11-29
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# EXPLORING AMAZON BEDROCK TRUSTED ACCESS API: USING FRONTIER AI WHILE KEEPING FULL DATA CONTROL

Summarizing an **AWS Machine Learning Blog** article on the **Amazon Bedrock Trusted Access API** (built in partnership with Anthropic), this blog explores how AWS solves a major enterprise dilemma: how organizations can adopt the most capable frontier AI models while maintaining strict data sovereignty, encryption control, and auditability inside their own AWS accounts.

Key points to know:

* **The Enterprise Challenge:** Frontier models such as **Claude Fable, Claude Mythos, and Claude Opus 5.5 / Sonnet 5.5** (accessed through specialized programs like CVP) require rigorous safety monitoring, yet regulated enterprises must ensure prompts and outputs remain under their own data governance.
* **Unified Control Plane:** The Amazon Bedrock Trusted Access API provides a single interface to discover provider safety programs, check account eligibility (`eligible`, `requestable`, `blocked`), and manage enrollment, governed centrally with **AWS IAM** and **Service Control Policies (SCPs)**.
* **Anthropic Launch Offerings (EFS & EDC):**
  * **Enterprise Frontier Safeguards (EFS):** Retained data is encrypted with the customer's own **AWS KMS key** and written directly into the customer's own **Amazon S3 bucket**, ensuring neither Anthropic nor Amazon Bedrock retains prompts past write.
  * **Enterprise Data Controls (EDC):** Uses AWS-managed storage and keys for simpler setup while still preventing model provider data retention.
* **6-Step End-to-End Architecture Flow:**
  1. Your application sends a **Model request** to Amazon Bedrock inference.
  2. Bedrock writes retained records through **Retention and key services** (`bedrock.amazonaws.com`).
  3. Data is encrypted using your **AWS KMS key** in your AWS account.
  4. Encrypted records are written directly to your **Amazon S3 bucket**.
  5. **Automated safety monitoring** (in AWS-owned and operated accounts) reads the data automatically to check for safety risks without human review by AWS or Anthropic.
  6. If flagged, a **Case for review** is created for your own security team to inspect and respond, while **AWS CloudTrail** logs every single KMS key and S3 bucket access by the service principal.

This architecture bridges frontier AI adoption and strict enterprise compliance, giving security teams complete visibility and control over encryption keys, storage buckets, and safety case reviews.

![Blog 3 - Amazon Bedrock Trusted Access API](/images/3-BlogsPosted/blog3.jpg)

**Link:** [AWS Study Group VN - Facebook Post](https://www.facebook.com/share/p/19Rm9k8a7p/)

**Guide / Reference:**
* [AWS Machine Learning Blog](https://aws.amazon.com/blogs/machine-learning/)
* [Amazon Bedrock Security and Compliance](https://docs.aws.amazon.com/bedrock/latest/userguide/security.html)
