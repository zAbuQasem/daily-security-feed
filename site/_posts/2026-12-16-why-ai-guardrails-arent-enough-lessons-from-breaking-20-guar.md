---
layout: post
title: "Why AI Guardrails Aren't Enough: Lessons from Breaking 20 Guardrails in a Week"
date: 2026-12-16 13:00:00 +0300
categories: [RSS]
tags: [ai-security, prompt-injection, chatbots, attack-techniques, guardrails]
toc: true
---

Salt Labs successfully bypassed guardrails on 20 public chatbots from major brands using four techniques: long-message bypass (hiding requests deep in lengthy text), customer-persona bypass (wrapping requests in friendly messages that bypass risk scoring), numeric-encoding bypass (hiding malicious requests as ASCII codes), and fictional-framing bypass (embedding requests as creative writing prompts). The research demonstrates that conversation-level guardrails alone cannot protect customer data when agentic chatbots have API access to perform real actions (refunds, account changes, code disclosure). Effective defense requires layered protection: conversation guardrails plus robust API-level access controls and authorization checks, not reliance on prompt-based restrictions alone.

[Read original article](https://salt.security/blog/why-ai-guardrails-arent-enough-lessons-from-breaking-20-guardrails-in-a-week){: .btn .btn-primary }
