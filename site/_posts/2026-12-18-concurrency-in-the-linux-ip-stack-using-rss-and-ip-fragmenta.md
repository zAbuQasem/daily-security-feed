---
layout: post
title: "Concurrency in the Linux IP stack using RSS and IP fragmentation"
date: 2026-12-18 08:00:00 +0300
categories: [RSS]
tags: [race-condition, kernel, networking, tcp, exploitation]
toc: true
---

Google Project Zero details CVE-2026-98432, a Linux kernel TCP race condition in concurrent packet processing, and demonstrates a novel exploitation technique using RSS (Receive-Side Scaling) and IP fragmentation. The attack exploits how NICs hash IP-fragmented TCP packets differently than normal packets—fragmented packets hash on IP address alone and bypass port-based queue distribution, causing fragments and normal packets from the same connection to arrive on different CPU cores concurrently. This alternate method bypasses the previously-discussed Multipath TCP approach and provides a practical remote trigger for kernel race conditions on systems with RSS-capable NICs.

[Read original article](https://projectzero.google/2026/12/linux-ip-concurrency.html){: .btn .btn-primary }
