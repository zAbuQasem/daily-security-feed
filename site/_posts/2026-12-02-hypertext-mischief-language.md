---
layout: post
title: "HyperText Mischief Language"
date: 2026-12-02 14:30:00 +0300
categories: [RSS]
tags: [xss, dom-clobbering, parser, sanitizer]
toc: true
---

PortSwigger Research demonstrates multiple attack vectors against 15 popular HTML sanitizers including DOMPurify, HTMLPurifier, Symfony, and OWASP java-html-sanitizer. Techniques include DOM clobbering via name attributes to hijack native functions, HTML entity integer overflow causing sanitizer/browser disagreement, AntiSamy crashes via oversized code points, dangling textarea exploitation, and conditional comment parsing flaws. These vulnerabilities enable XSS bypasses and application-level breaking attacks against widely-deployed sanitization libraries, with implications for any application using these libraries to sanitize user-controlled HTML.

[Read original article](https://portswigger.net/research/hypertext-mischief-language){: .btn .btn-primary }
