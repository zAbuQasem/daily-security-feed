---
layout: post
title: "PavokwiLoader"
date: 2026-12-01 00:00:00 +0300
categories: [RSS]
tags: [malware, stealer, rat, loader, anti-analysis]
toc: true
---

PavokwiLoader is an active malware family (41 builds, July–November 2026) delivering an HVNC remote access tool and browser stealer. The crypter unpacks a reflective loader that deploys either the HVNC—which clones the victim's browser profile to a hidden desktop and defeats Chrome App-Bound Encryption—or the stealer, injected into browsers to extract saved credentials, cookies, encryption keys, and 38+ wallet/password manager apps. Both payloads share anti-analysis primitives: per-build string encryption, indirect syscalls with call-stack spoofing, custom TLS 1.3 on raw sockets, PE header wiping, and ETW bypass. The stealer uses code derived from public ChromElevator to request the browser's elevation service for App-Bound key decryption. Tracked across 11 C2 domains (Ultahost + Cloudflare), delivered via masqueraded software downloads.

[Read original article](https://research.openanalysis.net/pavokwiloader/hvnc/rat/stealer/loader/2026/12/01/pavokwiloader.html){: .btn .btn-primary }
