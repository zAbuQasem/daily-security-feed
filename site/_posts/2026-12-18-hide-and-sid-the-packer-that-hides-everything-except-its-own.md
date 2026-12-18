---
layout: post
title: "Hide and Sid: the packer that hides everything except its own name"
date: 2026-12-18 00:00:00 +0300
categories: [RSS]
tags: [malware, android, packer, obfuscation, detection]
toc: true
---

Sid is a commercial Android packer wrapping diverse malware families, identified through a consistent signing certificate (CN=SID FUD, serial 0xed14546fdca0e429) and eight loader classes (SidAntiRoot, SidAntiTamper, SidFileless, etc.). Analyzed across 56 samples, it encrypts payloads and delivers them in-memory via InMemoryDexClassLoader, defeating signature-based and heuristic unpacking by embedding fake .so files, misnamed payloads (.png, .cfg, .bin), and junk files across nested random directories. Wrapped malware includes the DEVIL RAT, Groklem banker, and stealers targeting Indian banks (UCO, AXIS, BoI) and government services (PM KISAN, e-Challan, m-Parivahan). Detection via entropy analysis (high-entropy files without known headers starting with random IV bytes) and YARA rules provided in the report.

[Read original article](https://starlabs.sg/blog/2026/12-hide-and-sid-the-packer-that-hides-everything-except-its-own-name/){: .btn .btn-primary }
