---
layout: post
title: "HTB: Enigma"
date: 2026-12-19 14:45:00 +0300
categories: [RSS]
tags: [ctf, command-injection, rce, privilege-escalation]
toc: true
---

Detailed write-up of the HTB Enigma machine demonstrating a multi-stage exploitation chain: NFS share exposure leaks webmail credentials, which grant access to OpenSTAManager where command injection in zip filename handling and malicious module upload enable code execution. Privilege escalation exploits command injection in OliveTin's password field running as root. The write-up covers credential reuse, hash cracking, and multiple RCE vectors in real applications.

[Read original article](https://0xdf.gitlab.io/2026/12/19/htb-enigma.html){: .btn .btn-primary }
