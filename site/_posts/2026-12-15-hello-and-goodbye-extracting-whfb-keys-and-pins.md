---
layout: post
title: "Hello and Goodbye: Extracting WHfB Keys and PINs"
date: 2026-12-15 05:00:00 +0300
categories: [RSS]
tags: [cloud, credential-theft, post-exploitation, azure, privilege-escalation]
toc: true
---

Windows Hello for Business (WHfB) stores RSA-2048 private keys in an NGC container protected by a user PIN via DPAPI encryption; a two-layer key design means extracting a single PIN unlocks all authentication material. TrustedSec released HelloThief, a post-exploitation tool that extracts WHfB keys remotely over SMB using local admin credentials, then brute-forces the PIN offline (4-digit PIN ~15 seconds, 6-digit ~25 minutes with Python; GPU acceleration via Hashcat makes 6-digit cracking seconds-fast on RTX 4090). Once the PIN is recovered, attackers obtain the authentication RSA private key, can register a malicious device in Entra ID, and acquire a Primary Refresh Token (PRT) that satisfies MFA by default, allowing full authentication as the victim user and privilege escalation within the cloud environment. The attack chain requires only local admin access and applies to software-backed WHfB implementations, making it a significant post-compromise escalation path in Azure environments.

[Read original article](https://trustedsec.com/blog/hello-and-goodbye-extracting-whfb-keys-and-pins){: .btn .btn-primary }
