---
layout: post
title: "DOM Invader v3"
date: 2026-12-11 11:02:56 +0300
categories: [RSS]
tags: [xss, dom-xss, testing, csp, gadgets]
toc: true
---

DOM Invader v3, a complete rewrite in TypeScript, enhances PortSwigger's DOM-based XSS detection tool with automated exploitation confirmation via unique payload tracking across source-to-sink flows. New capabilities include DOM clobbering and HTML attribute gadget detection, URL parameter scanning with character-level encoding tracking, JSON/XML instrumentation, and real-time CSP/Trusted Types defense evaluation per sink. The tool now automatically confirms whether injected payloads execute in context and generates proof-of-concept exploits, while also detecting request sinks (fetch, XMLHttpRequest, WebSocket, etc.) that enable response hijacking attacks. Shipped in Burp 2026.12.2 with an AI command API for automated agent-driven scanning.

[Read original article](https://portswigger.net/research/dom-invader-v3){: .btn .btn-primary }
