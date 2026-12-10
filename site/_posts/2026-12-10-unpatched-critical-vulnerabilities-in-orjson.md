---
layout: post
title: "Unpatched critical vulnerabilities in orjson"
date: 2026-12-10 12:00:00 +0300
categories: [RSS]
tags: [rce, deserialization, supply-chain, python, orjson]
toc: true
---

Trail of Bits and OpenAI discovered critical unpatched vulnerabilities in orjson, a widely-used Python JSON library (8M daily downloads, 17K downstream packages). The vulnerabilities stem from a weak hash function in orjson's key-value deserialization cache, allowing attackers to induce cache collisions and forge or rewrite JSON payloads—both within a single operation and persistently across multiple deserializations. This enables arbitrary code execution during serialization of untrusted data and can be weaponized to forge valid JWT tokens (demonstrated via PoC showing admin privilege escalation). The vulnerabilities affect all versions from 3.10.6 (July 2024) through 3.13.0, with no upstream patch; despite repeated disclosure attempts, the maintainer ignored the reports. Trail of Bits released meteorjson, a patched fork maintained until May 31, 2027, as a temporary mitigation while users migrate to stdlib json or pydantic_core.

[Read original article](https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/){: .btn .btn-primary }
