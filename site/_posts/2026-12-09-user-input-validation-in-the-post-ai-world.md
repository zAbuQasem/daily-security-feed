---
layout: post
title: "User Input Validation In The Post-AI World"
date: 2026-12-09 00:00:00 +0300
categories: [RSS]
tags: [defensive, input-validation, injection, secure-coding]
toc: true
---

This article provides foundational guidance on input validation as a defensive control against injection attacks including XSS, SQL injection, command injection, SSRF, and header injection. The author emphasizes three critical patterns: validate at both load time and point of use to prevent TOCTOU gaps, enforce identical validation rules on both client and server (never trust client-side checks as a security boundary), and apply three practical validation techniques—regex for format checking, fixed value tables for enums, and denylists for edge cases. The article includes a practical checklist covering where validation should be applied (request entry points and all sinks like database queries, command execution, and outbound requests) and highlights that input validation removes broad attack surface with relatively low implementation cost compared to other controls.

[Read original article](https://jakewnuk.com/posts/user-input-validation-in-the-post-ai-world/){: .btn .btn-primary }
