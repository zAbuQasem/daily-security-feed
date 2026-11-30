---
layout: post
title: "AWS Security Digest #289 - Fingerprinted"
date: 2026-11-30 13:00:00 +0300
categories: [RSS]
tags: [cloud, detection, forensics, threat-intelligence]
toc: true
---

This AWS Security Digest curates two substantive security research pieces. The first analyzes CloudTrail fingerprinting of AWS CLI calls, documenting how metadata fields—including key ID prefixes, CLI user agent structure (with embedded command names like `md/command#ec2.describe-instances`), session IDs, and feature flags—enable forensic attribution of API activity and can be exploited or detected by defenders. The second examines ARTEX and Cairn, open-source agentic attack frameworks, showing how their Intent ID markers (e.g., `i8920`) leaked into victim account artifacts including IAM role session names, SSM command comments, S3 bucket/role/security group names, and KMS key aliases—providing defenders with reliable detection signatures for autonomous attack patterns. Both pieces offer practical insights for forensics, threat hunting, and detection engineering in cloud environments.

[Read original article](https://awssecuritydigest.com/past-issues/aws-security-digest-289){: .btn .btn-primary }
