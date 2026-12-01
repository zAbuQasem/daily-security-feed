---
layout: post
title: "Answering your questions about Anthropic's lattice cryptography results"
date: 2026-12-01 18:30:00 +0300
categories: [RSS]
tags: [cryptography, post-quantum, lattice, nist-standards, research]
toc: true
---

Trail of Bits analyzes Anthropic's quantum algorithms targeting structured lattice-based cryptography. The algorithms claim improved efficiency against power-of-two cyclotomic rings, but only at extremely large degrees—deployed ML-KEM, ML-DSA, and FN-DSA use small degrees (256–1024) and are not broken. While no immediate practical threat exists, this represents a novel attack vector on lattice structure that cryptographers must study further; the algorithms are already embedded in TLS (Chrome, Safari), Signal, iMessage, and OpenSSH, making this a significant infrastructure-scale research development requiring ongoing security assessment despite current safety.

[Read original article](https://blog.trailofbits.com/2026/12/01/answering-your-questions-about-anthropics-lattice-cryptography-results/){: .btn .btn-primary }
