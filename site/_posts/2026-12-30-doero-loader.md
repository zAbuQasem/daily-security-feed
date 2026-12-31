---
layout: post
title: "Doero Loader"
date: 2026-12-30 00:00:00 +0300
categories: [RSS]
tags: [malware, loader, infostealer, reverse-engineering, distribution]
toc: true
---

Doero Loader is an x64 C++ malware loader that downloads and executes payloads from C2 servers with country-based filtering, delivered by Amadey and Vidar botnets as of December 2026. The loader communicates via HTTP requests to XOR-encrypted (key 0x1b) JSON endpoints, maintaining a configurable server list padded with junk characters for update flexibility. Recently observed payloads include Warden Stealer, AvisLoader v1.3.2 (Tox-based botnet with no C2 dependency), WalletsAll Stealer, and ValetiStealer. The loader employs obfuscation tricks including dynamic icon replacement and file inflation (up to 900 MB with padding) to evade antivirus scanning. This is the first public technical analysis of Doero Loader, with comprehensive IOCs including C2 domains, payload hashes, download server infrastructure, and infrastructure sharing between variants.

[Read original article](https://research.openanalysis.net/doero/loader/amadey/vidar/2026/12/30/doero-loader.html){: .btn .btn-primary }
