---
layout: post
title: "AWS Security Digest #290 - Curve Ball"
date: 2026-12-07 13:00:00 +0300
categories: [RSS]
tags: [cryptography, cloud, authentication, ssrf]
toc: true
---

AWS Security Digest covering a critical cryptography weakness in P-256 elliptic curves privately disclosed to the NSA by AI labs, with speculation that the curve has degraded from infeasible to nation-state-achievable breaks. Chrome will stop trusting P-256 CA certificates on 15 March 2027; ACM certificates using P-256 key type are affected and must be reissued with RSA or P-384. Featured research includes agent attribution via CloudTrail using trusted identity propagation and App Attest, analysis of ACM certificate chains, and a detailed account of Perplexity's defense against an autonomous AI attacker that exploited metadata endpoint SSRF with IMDS tricks and DNS rebinding to hunt for AWS credentials.

[Read original article](https://awssecuritydigest.com/past-issues/aws-security-digest-290){: .btn .btn-primary }
