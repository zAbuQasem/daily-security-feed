---
layout: post
title: "Analysis of a proprietary mesh network protocol"
date: 2026-12-21 23:00:00 +0300
categories: [RSS]
tags: [iot, reversing, rce, ble, encryption]
toc: true
---

Quarkslab reverse-engineered Telink Mesh, a proprietary IoT mesh protocol used by Awox and other vendors, by analyzing radio frames and extracting 130+ firmware images from the mobile app. The analysis uncovered critical vulnerabilities: Awox's LTK (mesh encryption key) is only 8 hex characters (2^32 keyspace), crackable in ~4 minutes via brute force; OTA firmware updates lack index validation, allowing arbitrary flash read/write; and BLE authentication bypasses enable session hijacking and remote code execution. The researchers built custom Ghidra analysis tools for Telink's proprietary TC32 ISA and developed a test environment using Nordic nRF52840 dongles and the WHAD framework for radio-level protocol capture and injection, collectively demonstrating full remote compromise of mesh networks.

[Read original article](http://blog.quarkslab.com/analysis-of-a-proprietary-mesh-network-protocol.html){: .btn .btn-primary }
