---
layout: post
title: "It’s 10 p.m. Do you know what your crypto is doing?"
date: 2026-12-23 12:00:00 +0300
categories: [RSS]
tags: [cryptography, post-quantum, static-analysis, tooling, supply-chain]
toc: true
---

Trail of Bits released Cryptogrep, a static analysis tool that inventories cryptographic algorithm use across codebases to support post-quantum migration efforts. The tool scans for 26 cryptographic libraries across 9 languages (Go, Java, Kotlin, JavaScript, TypeScript, Python, Swift, C, C++) and classifies usage by algorithm type (AES-256, ChaCha20, X25519, etc.) and operation (encrypt, decrypt, sign, verify), outputting results as JSON, SARIF, or CycloneDX CBOM. It includes pre-built policies like `quantum-vulnerable` to flag non-post-quantum-secure algorithms such as X25519. This directly addresses NSA and OpenAI/Anthropic guidance on accelerating cryptographic transitions and provides practical automation for the first step of post-quantum readiness assessments.

[Read original article](https://blog.trailofbits.com/2026/12/23/its-10-p.m.-do-you-know-what-your-crypto-is-doing/){: .btn .btn-primary }
