---
layout: post
title: "Testing ubiquitous binary formats, Part 1: zlib(s)"
date: 2026-12-10 08:00:00 +0300
categories: [RSS]
tags: [zlib, memory-safety, fuzzing, binary-formats, tools]
toc: true
---

Google Project Zero presents ZForge, an LLM-powered synthesizer and intermediate-language fuzzer for testing complex binary format parsers, using zlib/DEFLATE as the first target. The tool generates syntactically valid but semantically invalid bitstreams and lifts/mutates them through an IL to systematically explore code paths in heavily-audited targets. Using ZForge, researchers discovered CVE-2026-28920—an uninitialized memory disclosure in apple-zlib's inflate() that affects Apple platforms including those with Memory Integrity Enforcement—demonstrating that even decade-old, widely-deployed compression code can harbor memory-safety bugs. The methodology is generalizable to other ubiquitous attack surfaces (HEVC, AV1) and addresses the fundamental challenge of constructing inputs that reach deep code paths in dense, complex decompression algorithms.

[Read original article](https://projectzero.google/2026/12/ubiquitous-binary-zlib.html){: .btn .btn-primary }
