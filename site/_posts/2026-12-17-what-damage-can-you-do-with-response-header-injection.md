---
layout: post
title: "What damage can you do with response header injection?"
date: 2026-12-17 13:56:31 +0300
categories: [RSS]
tags: [header-injection, cache-poisoning, csp, data-exfiltration, xss]
toc: true
---

This PortSwigger Research article demonstrates that response header injection is far higher-impact than commonly assumed. The research reveals multiple exploitation techniques: No-Vary-Search with cache-control converts reflected XSS into persistent stored XSS via disk cache; Clear-Site-Data enables session fixation by wiping existing authentication before injecting a malicious session cookie; and reporting headers (CSP report-sample, Trusted Types, Connection-Allowlist) enable silent data exfiltration of inline secrets, runtime user data, and all requests a page makes. The article covers browser-specific bypasses (e.g., Firefox accepting bare newlines instead of CRLF) and positions these as stepping stones in larger attack chains, fundamentally reframing response header injection as a critical vulnerability class rather than a low-impact issue.

[Read original article](https://portswigger.net/research/response-header-injection){: .btn .btn-primary }
