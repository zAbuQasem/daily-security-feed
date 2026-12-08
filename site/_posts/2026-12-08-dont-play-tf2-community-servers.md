---
layout: post
title: "Don't play TF2 community servers"
date: 2026-12-08 00:00:00 +0300
categories: [RSS]
tags: [rce, source-engine, aslr-bypass, disclosure]
toc: true
---

A researcher discovered a server-to-client remote code execution vulnerability in Team Fortress 2 that bypasses ASLR, allowing arbitrary code execution on clients connecting to malicious community servers. The exploit was reliably weaponized using an LLM and demonstrated via proof-of-concept video. Casual servers are unaffected, but community and MVM servers pose a risk until Valve patches the vulnerability. The issue was discovered during investigation of the Source engine following recent Portal 2 RCE attention.

[Read original article](https://mrbruh.com/tf2_disclosure/){: .btn .btn-primary }
