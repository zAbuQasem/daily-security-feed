---
layout: post
title: "To the Frontier and Back Again"
date: 2026-12-09 02:00:00 +0300
categories: [RSS]
tags: [0-day, windows, eop, aslr-bypass, llm]
toc: true
---

Two Windows Print Spooler 0-days discovered using Claude Code and validated against open-weight models: CVE-2026-57085 (pointer leak from SYSTEM process to bypass ASLR) and CVE-2026-84018 (use-after-free becoming write-what-where privilege escalation). Discovery took 76 minutes using patch diffing via ghidriff and iterative validation loops; local models (GLM, Qwen, DeepSeek) successfully replayed the hunt with varying degrees of assistance, demonstrating systematic AI-assisted vulnerability research methodology. Both bugs are patched; Print Spooler had 53 CVEs in 2026, the most in MSRC history.

[Read original article](https://clearbluejar.github.io/posts/to-the-frontier-and-back-again/){: .btn .btn-primary }
