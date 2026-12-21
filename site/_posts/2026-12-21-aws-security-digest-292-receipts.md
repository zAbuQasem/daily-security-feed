---
layout: post
title: "AWS Security Digest #292 - Receipts"
date: 2026-12-21 13:00:00 +0300
categories: [RSS]
tags: [cloud, aws, iam, s3, attack-analysis]
toc: true
---

Security digest curating three substantive AWS research findings: (1) IAM Role Manager's anti-least-privilege design that assigns PowerUserAccess to functions and cannot be scoped down when shared across workloads; (2) a real AWS sign-in phishing campaign using a leaked S3 upload key with AWSCompromisedKeyQuarantineV3 policy that still allows PutObject, enabling continuous redirector uploads; (3) AWS MCP server weaponization via the aws___run_script tool to execute Python and make arbitrary AWS API calls while evading CloudTrail audit trails. Each piece demonstrates concrete attack techniques against AWS infrastructure with technical depth.

[Read original article](https://awssecuritydigest.com/past-issues/aws-security-digest-292){: .btn .btn-primary }
