---
layout: post
title: "OpenAI GPT-6.3 Astra: An evaluation"
date: 2026-12-17 14:00:00 +0300
categories: [RSS]
tags: [ai, vulnerability, code-analysis, sast]
toc: true
---

SonarSource evaluated OpenAI's GPT-6.3 Astra against GPT-6.2 Astra on code security and quality using a 4,444-task Java benchmark analyzed with SonarQube. GPT-6.3 generates 60% more code while maintaining 85.29% functional pass rate, with significant per-line improvements: vulnerability density halved, cognitive complexity fell 20%, and bug density decreased ~20%. However, increased volume resulted in 24% more bugs and 50% more vulnerabilities in absolute terms, with notable increases in concurrency/threading bugs. The evaluation provides detailed severity breakdowns and category analysis, shifting the verification problem from individual line quality to total code review volume.

[Read original article](https://www.sonarsource.com/blog/openai-gpt-6-3-astra-evaluation/){: .btn .btn-primary }
