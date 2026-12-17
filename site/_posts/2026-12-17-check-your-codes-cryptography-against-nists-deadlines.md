---
layout: post
title: "Check your code's cryptography against NIST's deadlines"
date: 2026-12-17 14:00:00 +0300
categories: [RSS]
tags: [post-quantum, cryptography, supply-chain, compliance, cloud]
toc: true
---

NIST IR 8547 (October 2026) mandates deprecation of quantum-vulnerable public-key algorithms (RSA, ECC) after 2030 and complete disallowance after 2035. SonarQube Cloud's Cryptographic Posture Management generates a Cryptographic Bill of Materials (CBOM) by analyzing source code to inventory cryptographic assets—detecting RSA key generation, algorithm types, key sizes, and modes—and mapping each to source file and line number. The same asset receives different compliance verdicts depending on the policy applied (NIST IR 8547 Timeline vs. CNSA 2.0) and evaluation date, requiring organizations to understand both current and future compliance requirements. This directly supports Executive Order 14412 and OMB memo M-26-15 requiring federal agencies to maintain CBOMs, making it essential for any organization planning post-quantum migration.

[Read original article](https://www.sonarsource.com/blog/check-your-codes-cryptography/){: .btn .btn-primary }
