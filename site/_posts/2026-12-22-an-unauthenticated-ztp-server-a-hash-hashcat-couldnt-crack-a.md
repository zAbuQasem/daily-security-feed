---
layout: post
title: "An Unauthenticated ZTP Server, a Hash Hashcat Couldn't Crack, and an LLM"
date: 2026-12-22 05:00:00 +0300
categories: [RSS]
tags: [cisco, password-cracking, ztp, authentication, tooling]
toc: true
---

An unauthenticated Cisco Zero-Touch Provisioning (ZTP) server exposed device configuration files containing Type 9 password hashes ($14$ format). The author reverse-engineered Cisco's "convoluted" Type 9 format, discovering it applies scrypt to the output of an existing Type 5 (MD5-crypt) hash rather than the plaintext password—meaning attackers must run MD5-crypt followed by scrypt for each candidate. Using an LLM to accelerate format analysis and algorithm verification, they developed a Hashcat module (mode 38200) that enables GPU-accelerated cracking with standard wordlists and rules. The module was merged upstream within 24 hours, providing practical password recovery capability for this previously unsupported hash format found in Cisco devices undergoing firmware upgrades.

[Read original article](https://trustedsec.com/blog/an-unauthenticated-ztp-server-a-hash-hashcat-couldnt-crack-and-an-llm){: .btn .btn-primary }
