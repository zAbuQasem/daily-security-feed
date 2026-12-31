---
layout: post
title: "CryptoClipper (syncx)"
date: 2026-12-30 00:00:00 +0300
categories: [RSS]
tags: [malware, infostealer, cryptocurrency, persistence, loader]
toc: true
---

CryptoClipper is a newly disclosed C++ clipboard hijacker for 64-bit Windows that monitors the clipboard every 150 milliseconds and replaces cryptocurrency addresses with operator-controlled addresses by matching on the longest identical prefix while maintaining address type (e.g., bc1 Bitcoin → bc1). The malware contains 15 encrypted wallet address lists protected by a shared XOR key and is actively distributed by multiple major loaders including Amadey, SolarisLoader, and StealC since August 2026. It achieves persistence via Windows Run registry keys and can be deployed standalone or as a DLL injected into explorer.exe. Analysis of 55 known samples reveals 631 unique addresses and historical C2 reporting, with infrastructure overlaps suggesting a single operator.

[Read original article](https://research.openanalysis.net/cryptoclipper/clipper/solarisloader/amadey/2026/12/30/cryptoclipper.html){: .btn .btn-primary }
