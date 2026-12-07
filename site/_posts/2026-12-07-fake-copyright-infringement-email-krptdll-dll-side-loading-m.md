---
layout: post
title: "Fake Copyright Infringement Email: krpt.dll DLL Side-Loading Malware"
date: 2026-12-07 10:44:27 +0300
categories: [RSS]
tags: [malware, phishing, dll-sideloading, evasion, detection]
toc: true
---

Analysis of an active malware campaign delivering DLL side-loading malware via fake copyright infringement phishing emails targeting organizations in New Zealand. The delivery kit abuses a legitimate, signed WPS Office executable (wpspdf.exe) that automatically loads a malicious krpt.dll, bundled with a disguised WinRAR binary, encrypted payload, and 1,110 decoy documents to evade detection. The campaign structure matches previous Unit 42 research linking to PureLogs information stealer and PureRAT remote access trojan infrastructure. The article provides phishing email indicators, file structure breakdowns, detection cues, and response guidance for organizations that received the lure.

[Read original article](https://www.uncommonengineer.com/docs/hacker/copyright-notice-phishing-zip-wps-krpt-dll-sideloading){: .btn .btn-primary }
