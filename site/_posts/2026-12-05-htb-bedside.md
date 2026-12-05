---
layout: post
title: "HTB: Bedside"
date: 2026-12-05 14:45:00 +0300
categories: [RSS]
tags: [ctf, deserialization, rce, privilege-escalation, exploit-chain]
toc: true
---

A detailed write-up of the HTB Bedside machine, which exploits a chain of vulnerabilities in a medical clinic's research portal. The attacker gains initial RCE by exploiting a deserialization flaw in pdfminer.six's font mapping handling when processing uploaded PDFs. From the compromised container, they abuse a directory traversal in an internal esm.sh development server to retrieve an SSH key, then escalate to root by abusing a sudo rule that allows execution of a MONAI model training script—planting a malicious PyTorch checkpoint in a shared directory that gets deserialized during script execution. The write-up demonstrates a multi-stage exploit chain combining PDF processing vulnerabilities, path traversal, container escape, and unsafe deserialization patterns.

[Read original article](https://0xdf.gitlab.io/2026/12/05/htb-bedside.html){: .btn .btn-primary }
