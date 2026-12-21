---
layout: post
title: "Playing with patch diffing: achieving RCE from KB5002870 (SharePoint)"
date: 2026-12-20 00:00:00 +0300
categories: [RSS]
tags: [cve, sharepoint, rce, patch-diffing, .net]
toc: true
---

A technical write-up on exploiting CVE-2026-40365 (SharePoint RCE) through patch diffing analysis of KB5002870. The author reverse-engineered the patch by extracting and decompiling DLLs using a custom Python wrapper around 7-zip and patched ILSpy, then compared pre- and post-patch .NET bytecode to identify the vulnerability. The exploit targets .NET deserialization flaws; the author achieved a working PoC in a lab environment (SharePoint 2019) but notes limited expertise in this domain. The methodology demonstrates practical patch analysis techniques applicable to other .NET applications.

[Read original article](https://adepts.of0x.cc/SharePoint-RCE-KB50002870/){: .btn .btn-primary }
