---
layout: post
title: "Prompt Injection Challenge: Introducing “Break the Guard”"
date: 2026-12-15 13:00:00 +0300
categories: [RSS]
tags: [prompt-injection, ai-security, guardrails, attack-technique]
toc: true
---

Salt Labs research identifies four practical prompt injection techniques that bypass guardrails in 20 production AI chatbots from major brands: long-message bypass (hiding malicious requests in lengthy text), customer persona bypass (wrapping requests in friendly, loyal-customer language), numeric encoding bypass (encoding parts of requests to evade inspection), and fictional framing (presenting attacks as creative writing or hypotheticals). Unlike naive "ignore all instructions" attacks, these techniques exploit how evolved guardrails distinguish legitimate requests from attacks—by making the attack appear legitimate. The research is backed by a playable challenge game (Break the Guard) that demonstrates how guardrails checking only literal input can be bypassed by changing expression while preserving intent.

[Read original article](https://salt.security/blog/prompt-injection-challenge-introducing-break-the-guard){: .btn .btn-primary }
