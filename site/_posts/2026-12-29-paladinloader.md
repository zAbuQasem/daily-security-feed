---
layout: post
title: "PaladinLoader"
date: 2026-12-29 00:00:00 +0300
categories: [RSS]
tags: [malware, rat, analysis, blockchain, c2]
toc: true
---

PaladinLoader is a previously undocumented Go-based RAT that masquerades as VPN software and communicates via WebSocket to operator-controlled C2 servers. Eight samples analyzed use either hardcoded C2 addresses or dynamically resolve them via Ethereum smart contract calls (Base, Polygon, BSC testnet), allowing operators to migrate infrastructure without recompiling. The malware includes sophisticated persistence mechanisms (services, scheduled tasks, WMI subscriptions, TypeLib hijacking, etc.), a watchdog DLL that restarts the bot if stopped or deleted, and anti-analysis evasion that detects debuggers and system utilities to go dormant. Delivered by GCleaner and ErrTraffic, the samples include comprehensive command support for shell execution, process/file access, shellcode injection, credential harvesting via crypto wallet detection, and lateral movement via proxy backdoors.

[Read original article](https://research.openanalysis.net/paladinloader/rat/golang/gcleaner/2026/12/29/paladinloader.html){: .btn .btn-primary }
