---
layout: post
title: "Managing your post-quantum cryptography transition"
date: 2026-12-10 00:00:00 +0300
categories: [RSS]
tags: [pqc, cryptography, tls, ssh, infrastructure]
toc: true
---

Following the NSA's December 2, 2026 advisory, this guide addresses the urgent transition to post-quantum cryptography (PQC) to defend against "harvest now, decrypt later" attacks, where adversaries collect encrypted traffic today for future decryption once quantum computers break RSA and ECC. The article explains PQC's hybrid approach (e.g., X25519MLKEM768 combining conventional and quantum-resistant algorithms) and outlines a three-stage migration covering network encryption (TLS 1.3, SSH) and digital signatures on software artifacts and authentication tokens. Critical deadlines include Chrome distrusting P-256 chains in early 2027, with NIST and federal requirements to migrate off RSA/ECC by 2030–2035, making proactive inventory and gradual rollout essential for large organizations.

[Read original article](https://www.datadoghq.com/blog/pqc-transition/){: .btn .btn-primary }
