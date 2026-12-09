---
layout: post
title: "Microsoft Patch Tuesday for December 2026 — Snort rules and prominent vulnerabilities"
date: 2026-12-08 21:47:53 +0300
categories: [RSS]
tags: [patch-tuesday, rce, azure, hypervisor, exploitation]
toc: true
---

Microsoft's December 2026 Patch Tuesday addresses 1,330 vulnerabilities, including 108 critical ones and 79 critical RCEs, with 2 currently exploited in the wild. Key critical RCEs include SharePoint deserialization and heap buffer overflow flaws (9.8 CVSS), .NET Framework code injection (9.8 CVSS), and Exchange Server heap buffer overflow (8.1 CVSS)—all network-exploitable. Azure API Management suffers a critical privilege escalation via incorrect authorization (9.8 CVSS). Windows Hyper-V contains 10 vulnerabilities (RCE and privilege escalation) stemming from use-after-free, heap buffer overflows, and race conditions, mostly requiring local or authorized access (CVSS 7.0–8.0). Microsoft explicitly identifies certain CVEs as more likely to be exploited operationally.

[Read original article](https://blog.talosintelligence.com/microsoft-patch-tuesday-for-december-2026/){: .btn .btn-primary }
