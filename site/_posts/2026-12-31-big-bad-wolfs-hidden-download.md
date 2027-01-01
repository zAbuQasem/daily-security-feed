---
layout: post
title: "Big Bad Wolf’s Hidden Download"
date: 2026-12-31 00:00:00 +0300
categories: [RSS]
tags: [malware, rat, worm, crypto-theft, supply-chain]
toc: true
---

Big Bad Wolf, a Chinese RAT active since 2015, contains a hidden thread that automatically downloads and executes LaofuMiner 10–20 days after infection without operator knowledge. The hidden download mechanism is embedded in the RAT's code, checks for systems with ≥4 logical processors, avoids the operator's C2 domain, and silently runs once per month or at month boundaries. LaofuMiner has evolved from Monero mining to Bitcoin private-key brute-forcing (searching a public puzzle worth ~7.1 BTC) and includes a worm (`SmbEten.dll`) that spreads via EternalBlue and steals Bitcoin wallet files. Analysis of compilation dates, C2 infrastructure, and server activity shows active ongoing development and deployment through December 2026, with detailed IOCs across RAT loaders, miners, and worm components.

[Read original article](https://research.openanalysis.net/bigbadwolf/laofuminer/rat/worm/2026/12/31/big-bad-wolf-hidden-download.html){: .btn .btn-primary }
