---
layout: post
title: "TriadStealth"
date: 2026-12-31 00:00:00 +0300
categories: [RSS]
tags: [malware, infostealer, c2, windows, reverse-engineering]
toc: true
---

TriadStealth is a .NET information stealer that uses a multi-process architecture (brain + two guardian watchdog processes) to maintain persistence and collect sensitive data including documents, cookies, crypto wallet addresses, credit cards, and keylogs via HTTP C2 communication without TLS. The malware encrypts C2 traffic using XOR followed by AES-256-CBC with server-supplied keys, and can execute arbitrary commands and deploy ScreenConnect remote access. Several data-harvesting functions fail due to implementation errors: Chrome/Edge password decryption uses incorrect IV length, Firefox password parsing uses wrong JSON field names, and BIP39 wallet phrase validation uses an incomplete word list that rejects ~96% of valid phrases. The analysis provides complete IOC package including C2 IP, file paths, command-line signatures, and decryption code, with no prior public reporting identified.

[Read original article](https://research.openanalysis.net/triadstealth/infostealer/screenconnect/2026/12/31/triadstealth.html){: .btn .btn-primary }
