---
layout: post
title: "XSS golfing with AI"
date: 2026-12-22 13:55:03 +0300
categories: [RSS]
tags: [xss, javascript, exploit, prototype-pollution]
toc: true
---

PortSwigger Research demonstrates novel XSS vectors using AI assistance to exploit JavaScript's `using` declaration with `Symbol.dispose`, progressively golfing payloads from 127 to 70+ characters with no spaces, quotes, parentheses, brackets, or backticks. The core technique manipulates `Event.prototype.__proto__` to inject a malicious object into the prototype chain; when events fire afterward and convert to strings, they inherit the attacker's `toString` method or array properties. Advanced vectors abuse `Symbol.match` with eval, leverage prototype swapping to hijack event conversion, and use HTML element properties (like `id` attributes) to supply data without quotes. These findings reveal exploitable quirks in modern JavaScript (especially new features like `using`) that significantly expand the payload space for XSS in contexts with strict character restrictions.

[Read original article](https://portswigger.net/research/xss-golfing-with-ai){: .btn .btn-primary }
