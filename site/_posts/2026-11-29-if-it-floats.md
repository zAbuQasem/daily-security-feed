---
layout: post
title: "If it floats..."
date: 2026-11-29 23:28:54 +0300
categories: [RSS]
tags: [floating-point, javascript, cpu, edge-cases, programming]
toc: true
---

Exploration of IEEE 754 floating-point quirks across programming languages, demonstrating counterintuitive behaviors: NaN is never equal to itself but NaN**1e-350 equals 1; Infinity is always equal to itself; NaN taints most operations but not all; Boolean evaluation differs between C (NaN is true) and JavaScript (NaN is false). The article covers practical impacts including precision-induced infinite loops in JavaScript (1e16 + 1 may not increment) and sparse array indexing with floats where NaN always maps to the same slot across different values. Includes a CPU detection technique exploiting signbit(0/0.0) differences between genuine and counterfeit processors.

[Read original article](https://blog.coredump.cx/p/if-it-floats){: .btn .btn-primary }
