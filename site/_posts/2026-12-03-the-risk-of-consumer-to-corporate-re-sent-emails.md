---
layout: post
title: "The Risk of Consumer-to-Corporate Re-Sent Emails"
date: 2026-12-03 23:00:13 +0300
categories: [RSS]
tags: [phishing, email, evasion, bypass, cloud]
toc: true
---

Palo Alto Networks Unit 42 identifies a phishing bypass vector through email re-sending rules: when employees configure personal email accounts to redirect messages to corporate inboxes, the underlying RFC 5322 Resent-* header mechanism preserves original sender identity and authentication while omitting forwarding indicators, allowing phishing to traverse corporate secure email gateways undetected. Analysis across 37 organizations found 380 phishing emails in 7,000+ re-sent messages, with 90% successfully bypassing SEGs. The attack is particularly effective against AI-driven email security tools that use content and language context for detection. This unmonitored entry vector persists regardless of corporate email policies and poses escalating risk as malicious content accumulates in dormant corporate inboxes without human review.

[Read original article](https://unit42.paloaltonetworks.com/resent-email-phishing-bypass/){: .btn .btn-primary }
