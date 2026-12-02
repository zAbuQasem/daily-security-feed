---
layout: post
title: "plc2shell.com"
date: 2026-12-01 17:43:04 +0300
categories: [RSS]
tags: [ics, rce, memory-corruption, ot-infrastructure, supply-chain]
toc: true
---

Security researchers discovered ~40 vulnerabilities in CODESYS Control Runtime affecting industrial control systems worldwide; 11 have been published with the most critical (CVE-2026-127148, CVSS 9.8) allowing unauthenticated pre-authentication memory corruption leading to arbitrary code execution on PLCs without credentials. The vulnerability was reliably exploited on Windows, Linux, VxWorks, and physical Schneider Electric Modicon M241 devices despite modern protections like ASLR. CODESYS is embedded in 10M+ controllers from 500+ manufacturers including Schneider Electric, ABB, WAGO, and Phoenix Contact, making this a critical supply-chain threat affecting industrial infrastructure globally. Patches are staged across vendor firmware integrations with rollout continuing through December 2026, leaving legacy unsupported devices permanently vulnerable and necessitating network segmentation as interim defense.

[Read original article](https://plc2shell.com){: .btn .btn-primary }
