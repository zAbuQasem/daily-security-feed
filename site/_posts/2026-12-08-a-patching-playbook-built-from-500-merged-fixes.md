---
layout: post
title: "A patching playbook built from 500+ merged fixes"
date: 2026-12-08 12:00:00 +0300
categories: [RSS]
tags: [patch-management, supply-chain, regression-testing, open-source, threat-modeling]
toc: true
---

Trail of Bits shares a systematic patching playbook derived from 500+ merged fixes to critical open-source projects (PHP, Node.js, SQLite, OpenSSL). The methodology centers on three technical practices: using threat models to triage findings accurately (e.g., liboqs removed 7/22 weak findings via threat model), automating bug reproduction and verification via the `patching-bugs` plugin (requiring proof that tests fail on baseline, pass on patched code, fail after revert), and regression hunting via `regression-hunt` (which caught 25% fewer false positives). Analysis of 130+ merged patches revealed 21 introduced regressions, motivating separate-agent verification workflows. The playbook provides concrete templates, plugins, and documentation guidelines (THREAT_MODEL.md, AGENTS.md, PATCHING_GUIDELINES.md) to accelerate fix review and narrow the exploitation window.

[Read original article](https://blog.trailofbits.com/2026/12/08/a-patching-playbook-built-from-500-merged-fixes/){: .btn .btn-primary }
