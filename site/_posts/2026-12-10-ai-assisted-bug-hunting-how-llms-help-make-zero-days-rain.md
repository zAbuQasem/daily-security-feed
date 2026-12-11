---
layout: post
title: "AI-Assisted Bug Hunting: How LLMs Help Make Zero-Days Rain"
date: 2026-12-10 21:10:06 +0300
categories: [RSS]
tags: [windows, privilege-escalation, dll-hijacking, ai-research]
toc: true
---

Two Windows local privilege escalation zero-days (StorSvc and WPTaskScheduler) exploit phantom DLL hijacking—a known pattern class where SYSTEM-privilege services call LoadLibraryW with bare DLL filenames that don't exist, causing Windows to search writable PATH directories. StorSvc allows instant SYSTEM escalation via RPC call SvcResetUICC(opnum 6) which loads SprintCSP.dll; WPTaskScheduler triggers on reboot when loading WptsExtensions.dll. The key insight is systematic AI-assisted hunting: rather than manual binary auditing and Process Monitor filtering, researchers used LLMs to accelerate the discovery workflow at scale, finding exploitable instances in default Windows services. Both vulnerabilities are now patched; exploitation chains include Cobalt Strike BOF implementations for operational use.

[Read original article](https://www.blackhillsinfosec.com/ai-assisted-bug-hunting/){: .btn .btn-primary }
