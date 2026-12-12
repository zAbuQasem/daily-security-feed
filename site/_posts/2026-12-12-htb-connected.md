---
layout: post
title: "HTB: Connected"
date: 2026-12-12 14:45:00 +0300
categories: [RSS]
tags: [ctf, sqli, cve, rce, privesc]
toc: true
---

HTB write-up exploiting CVE-2025-57819, an unauthenticated stacked-queries SQL injection in FreePBX 16.0.40.7's /admin/ajax.php endpoint. The vulnerability allows writing jobs into the cron_jobs database table to achieve initial RCE as the web user. Privilege escalation leverages incron file triggers in three ways: command injection in trigger filenames, writing to sourced configuration files executed by restart scripts, and updating hook scripts with manipulated signatures. Demonstrates complete exploitation chain from unauthenticated SQL injection to root access on a widely-deployed telephony platform.

[Read original article](https://0xdf.gitlab.io/2026/12/12/htb-connected.html){: .btn .btn-primary }
