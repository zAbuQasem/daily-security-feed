---
layout: post
title: "The Rise and Fall of Guardrails"
date: 2026-12-15 13:00:00 +0300
categories: [RSS]
tags: [prompt-injection, ai-security, jailbreak, guardrails]
toc: true
---

Salt Labs systematically bypassed conversational guardrails on 20+ chatbots from major companies (combined market cap $550B+) using prompt injection and jailbreak techniques. Attackers can exploit two core weaknesses: guardrails rely on semantic classification rather than true intent verification, and they balance security against latency and false positives, creating gaps for adversarial inputs. Demonstrated attacks include context-wrapping (burying requests in benign messages), role-playing (social engineering), and indirect phrasing to bypass both input filters and system prompt constraints. Layer 1 guardrails (conversational controls) are distinct from Layer 2 (access controls); this research targets Layer 1 and shows attackers can extract internal directives, enable unrestricted LLM calls, and prepare follow-up attacks against backend APIs and business logic.

[Read original article](https://salt.security/blog/the-rise-and-fall-of-guardrails){: .btn .btn-primary }
