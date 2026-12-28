---
layout: post
title: "AWS Security Digest #293 - Slim Pickings"
date: 2026-12-28 13:00:00 +0300
categories: [RSS]
tags: [supply-chain, ci-cd, cloud, template-injection, bedrock]
toc: true
---

AWS Security Digest #293 curates multiple security findings: Julia language ecosystem suffered CI/CD secret compromise with encrypted AWS keys leaked through benchmark output, with CloudTrail logging hundreds of Bedrock API calls (mostly blocked by tight IAM permissions demonstrating least privilege effectiveness); AWS Serverless MCP Server had a template injection flaw allowing unauthorized IAM role creation via AI agent-read content; Bedrock third-party model calls can inadvertently create AWS Marketplace subscriptions without explicit user action. The digest also highlights IETF's draft Cloud Resource Identifier Templates (CRIT) spec for standardizing cloud vulnerability disclosure formats that tools can parse to automatically identify affected resources.

[Read original article](https://awssecuritydigest.com/past-issues/aws-security-digest-293){: .btn .btn-primary }
