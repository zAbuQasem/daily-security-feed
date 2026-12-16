---
layout: post
title: "Govern AI agent tool calls with Datadog AI Gateway"
date: 2026-12-16 00:00:00 +0300
categories: [RSS]
tags: [ai, governance, tool-policies, defense]
toc: true
---

Datadog's AI Gateway tool policies provide deterministic enforcement of business rules on agent tool calls before execution. The system evaluates proposed tool calls against conversation history using Dogwood (a policy language built on Cedar formal methods), eliminating reliance on probabilistic LLM-based guardrails. Tool policies operate in monitor-only or blocking modes, sit outside the agent code, and provide audit trails. The article demonstrates the approach with an airline support agent example, showing how policies can enforce constraints like requiring a reservation lookup within 30 minutes before allowing cancellations, with refinement workflows to reduce false positives.

[Read original article](https://www.datadoghq.com/blog/ai-gateway-tool-policies/){: .btn .btn-primary }
