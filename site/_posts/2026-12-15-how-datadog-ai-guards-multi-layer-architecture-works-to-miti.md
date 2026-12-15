---
layout: post
title: "How Datadog AI Guard’s multi-layer architecture works to mitigate agentic threats"
date: 2026-12-15 00:00:00 +0300
categories: [RSS]
tags: [ai-security, prompt-injection, detection-architecture, vendor]
toc: true
---

Datadog AI Guard uses a four-layer architecture to detect agentic threats in real time. Layer 1 applies static rules (regex, blocklists, sensitive data scanning); Layer 2 uses a small tuned LM to catch 96% of interactions under 100ms; Layer 3 escalates flagged interactions to a larger reasoning model for context-aware analysis and attack classification; Layer 4 reviews past decisions to reduce false positives and improve detection accuracy. The system traces detected threats back to conversation context, system prompts, and tool calls to identify indirect prompt injections and evaluate behavior anomalies, with support for blocking malicious tool calls before execution.

[Read original article](https://www.datadoghq.com/blog/ai-guard-architecture/){: .btn .btn-primary }
