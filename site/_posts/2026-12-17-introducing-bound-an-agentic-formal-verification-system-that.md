---
layout: post
title: "Introducing Bound: An agentic formal verification system that turns software artifacts into checked formal models"
date: 2026-12-17 00:00:00 +0300
categories: [RSS]
tags: [formal-verification, vulnerability-discovery, ai-security, tool, access-control]
toc: true
---

Bound is an agentic autoformalization system that uses AI agents to build formal models of real codebases and search for vulnerabilities. Rather than relying on LLM-generated vulnerability candidates, Bound translates software guarantees into formal properties, constructs models from running code, and uses theorem provers (Z3, TLA+, Lean) to exhaustively search for counterexamples—then confirms findings by replaying attacks on unmodified software and validating fixes. Datadog demonstrated Bound on three widely-used systems, discovering: a file-access bypass in FastMCP where missing `sub` fields in OAuth tokens caused identity confusion (CVSS 8.6); a request-signing vulnerability in LiteLLM where duplicate server names bypassed authentication (CVSS 8.3); and a Kubernetes pod-creation privilege escalation in Datadog Agent (CVSS 9.0). The approach reduces false positives inherent to LLM-based scanning and enables incremental rechecking when code changes, moving beyond single-scan-per-commit workflows.

[Read original article](https://www.datadoghq.com/blog/ai/introducing-bound-an-agentic-formal-verification-system/){: .btn .btn-primary }
