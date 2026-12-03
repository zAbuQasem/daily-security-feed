---
layout: post
title: "Perspectives on the Cryptographic Threat Horizon"
date: 2026-12-02 23:00:38 +0300
categories: [RSS]
tags: [cryptography, post-quantum, supply-chain, hndl, threat-intelligence]
toc: true
---

Anthropic's November 2026 lattice cryptography papers describe a theoretical quantum attack on ML-KEM/ML-DSA requiring >2^1000 quantum gates—currently impractical but mathematically sound. CIRG confirmed current encryption remains unbroken; however, frontier AI is compressing decades of cryptanalytic research into months, eroding confidence in long-term HNDL defenses. Threat actors are already operationalizing post-quantum encryption: FiveHands deployed NTRUEncrypt in 2021, North Korea's Lazarus Group wrapped ML-KEM-1024 around LPEClient malware in 2025, and Kyber ransomware emerged by March 2026. The article emphasizes that pausing PQC migration and betting on a single standard are both mistakes; defenders must implement hybrid key exchange (classical + ML-KEM) and cryptographic agility to maintain resilience as theoretical attacks mature into practical threats.

[Read original article](https://unit42.paloaltonetworks.com/cryptographic-threat-horizon/){: .btn .btn-primary }
