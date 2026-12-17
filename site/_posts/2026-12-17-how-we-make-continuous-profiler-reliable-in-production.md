---
layout: post
title: "How we make Continuous Profiler reliable in production"
date: 2026-12-17 00:00:00 +0300
categories: [RSS]
tags: [memory-safety, profiling, php, testing, reliability]
toc: true
---

Datadog describes a production use-after-free bug in their PHP profiler triggered when a third-party extension violated threading rules in NTS builds. The profiler cached function/file name strings in thread-local storage but stored pointers in a shared runtime cache; when the background thread exited, strings were freed while cached pointers remained dangling. The fix moves string ownership to PHP module globals to align their lifetime with cache entries. The article details root-cause investigation, the fix, why existing tests failed (assumed main-thread-only execution), and broader testing methodology for profiler reliability including regression tests, behavior verification, and resource consumption checks across runtimes.

[Read original article](https://www.datadoghq.com/blog/continuous-profiler-reliability-testing/){: .btn .btn-primary }
