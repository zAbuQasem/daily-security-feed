---
layout: post
title: "Scaling API security findings with streaming and bounded memory"
date: 2026-12-14 00:00:00 +0300
categories: [RSS]
tags: [api-security, infrastructure, compliance, scaling, detection]
toc: true
---

Datadog's engineering post describes how they redesigned their API findings pipeline to scale from thousands to millions of endpoints while adding pass findings for compliance frameworks like OWASP API Top 10. The system moved from a unary gRPC model with a 4 MB response ceiling to server-side streaming with ~1,000-endpoint chunks, reducing peak memory usage from ~1 GB to ~150 MB regardless of organization size. Key architectural changes include: an active-organizations cache table for stable scheduling (eliminating "cadence flapping"), chunked streaming to process endpoints incrementally, per-organization rate limiting to prevent saturation, and rethinking pass-rule semantics at scale—addressing the deceptively complex question of what it means for an endpoint to pass a security rule when reasoning about millions of entities.

[Read original article](https://www.datadoghq.com/blog/engineering/scaling-api-security-findings-with-streaming-and-bounded-memory/){: .btn .btn-primary }
