---
layout: post
title: "Keep Calm and 'CyberArmor' On: the Key's in the Door"
date: 2026-12-20 00:00:00 +0300
categories: [RSS]
tags: [malware, android, reverse-engineering, obfuscation, threat-intel]
toc: true
---

Five BTMOB RAT samples (December 2026, Brazilian lures) are packed with CyberArmor, an open-source Android APK hardening toolkit that uses envelope encryption: a data encryption key (DEK) encrypts dex files with AES-256-GCM, while a key encryption key (KEK) stored in the native library libcyberarmor.so encrypts the DEK. The malware uses a multi-stage dropper chain: first stage decrypts embedded assets using HKDF-derived AES-GCM keys; second stage uses AES-CBC to extract and install base.apk; third stage (CyberArmor stub) unwraps the DEK and decrypts the BTMOB RAT dex files at runtime. All five samples carry their own keys and C2 IPs, with detection rules provided to identify CyberArmor-packed APKs.

[Read original article](https://starlabs.sg/blog/2026/12-keep-calm-and-cyberarmor-on-the-keys-in-the-door/){: .btn .btn-primary }
