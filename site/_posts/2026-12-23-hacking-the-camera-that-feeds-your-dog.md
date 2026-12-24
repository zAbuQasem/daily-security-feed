---
layout: post
title: "Hacking the Camera That Feeds Your Dog"
date: 2026-12-23 14:30:01 +0300
categories: [RSS]
tags: [iot, firmware, rce, privilege-escalation, reverse-engineering]
toc: true
---

A comprehensive security review of the Petcube Bites 2 Lite pet camera reveals critical vulnerabilities across multiple layers. The firmware's OTA update mechanism lacks cryptographic signature verification, relying only on MD5 checksums supplied by the update server, allowing an attacker with MITM capability to inject arbitrary firmware and execute code as root. The researcher extracted the firmware using Ghidra and demonstrated how the update flow executes untrusted shell scripts with root privileges. Additional attack vectors were identified in the mobile app, cloud backend, and streaming architecture. All findings were responsibly disclosed to Petcube before publication, exposing material gaps between the vendor's published security assurances and the actual implementation.

[Read original article](https://blog.scrt.ch/2026/12/23/hacking-the-camera-that-feeds-your-dog/){: .btn .btn-primary }
