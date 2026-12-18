---
layout: post
title: "Oracle24Shell: Pre-authentication RCE in Oracle Database (CVE-2026-127507)"
date: 2026-12-18 00:00:00 +0300
categories: [RSS]
tags: [rce, cve-2026-127507, oracle, pre-auth, buffer-overflow]
toc: true
---

CVE-2026-127507 is a critical pre-authentication integer underflow in Oracle Database's XML DB HTTP Authorization parsing. A malformed `Authorization: aws ":` header triggers a 16-bit underflow in the username length field, writing a NUL byte 64 KB past a buffer. Through heap grooming, an attacker can corrupt a stream pointer in the XDB request object, which the error handler passes to `system()`, yielding RCE as the oracle OS user. Affects Oracle Database 19c (19.3–19.32), 21c (21.3–21.24), and 23ai (23.4.0–23.26.3); ~38,800 hosts expose the listener, with working exploits publicly available within days of the December 2026 patch. Datadog independently reproduced the vulnerability on default Oracle Database Free 23.26.3 for under $25 in AI API costs.

[Read original article](https://securitylabs.datadoghq.com/articles/oracle24shell-pre-authentication-rce-oracle-database/){: .btn .btn-primary }
