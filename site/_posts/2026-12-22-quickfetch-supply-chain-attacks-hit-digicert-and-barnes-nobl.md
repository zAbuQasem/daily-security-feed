---
layout: post
title: "QuickFetch supply chain attacks hit DigiCert and Barnes & Noble"
date: 2026-12-22 00:00:00 +0300
categories: [RSS]
tags: [supply-chain, card-skimming, webrtc, evasion, malware]
toc: true
---

QuickFetch, an active group since June 2026, conducts supply chain attacks targeting e-commerce checkout flows by injecting loaders into legitimate third-party vendor scripts hosted on cloud storage and directly on victim servers. The attackers add minimal code modifications—often a single line—that trigger a loader checking for checkout pages; the loader then opens a WebRTC connection to attacker-controlled servers to receive and execute an RSA-encrypted card skimmer, bypassing Content Security Policy detection since WebRTC traffic isn't governed by `connect-src` rules. Victims include major retailers (Lowe's, Spectrum, Gap, Fandango) and infrastructure firms (DigiCert), with over 70 targets compromised via shared infrastructure, a consistent RSA key, and cloud storage credentials or misconfigurations. The group has escalated from small PrestaShop/OpenCart stores to large retailers and software vendors since October 2026, demonstrating active adaptation and ongoing threat.

[Read original article](https://sansec.io/research/quickfetch-supply-chain-attacks){: .btn .btn-primary }
