---
layout: post
title: "Countering AI with AI: Reconstructing UAT-10147’s observed operational attack chain"
date: 2026-12-03 11:00:00 +0300
categories: [RSS]
tags: [threat-intelligence, forensics, ai, apt, intrusion]
toc: true
---

Cisco Talos analyzed 6,360 files and 15GB of data from an exposed UAT-10147 C2 server, reconstructing operational attack chains targeting 650,000+ internet-facing systems (primarily Asia-Pacific). The exposed infrastructure contained reconnaissance lists, exploit scripts, web shells, execution logs, and password dictionaries. Talos demonstrates a hybrid forensic workflow combining deterministic preprocessing with LLM-assisted analysis to correlate scripts with execution logs and reconstruct timelines of intrusions like a Vietnamese government targeting operation against ArcGIS services. The analysis also establishes a provenance-first evidence hierarchy for detecting AI-assisted threat actor tooling, identifying limitations of token-frequency and AST-based detection when adversaries refactor LLM outputs. The methodology shows LLMs accelerate forensic description and diagnosis but cannot replace human validation of compromise and attribution.

[Read original article](https://blog.talosintelligence.com/countering-ai-with-ai-reconstructing-uat-10147s-observed-operational-attack-chain/){: .btn .btn-primary }
