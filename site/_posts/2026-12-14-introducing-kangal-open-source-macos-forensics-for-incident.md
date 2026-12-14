---
layout: post
title: "Introducing Kangal: Open source macOS forensics for incident response and threat hunting"
date: 2026-12-14 00:00:00 +0300
categories: [RSS]
tags: [forensics, macos, detection, incident-response, tooling]
toc: true
---

Kangal is an open-source macOS forensics collector built by Datadog for incident response and threat hunting at scale. It features 49 modular collection modules that defensively parse artifacts and output structured JSONL records; triage collections complete in ~25 seconds while full forensic timelines (200M+ records) finish in under 15 minutes. The tool streams results without disk writes, supports remote deployment across thousands of hosts, and includes comprehensive documentation for each collected artifact's forensic significance. Kangal enriches evidence locally (e.g., decoding Chrome navigation categories and qualifiers) and ships results directly to log agents or S3, making data immediately searchable in SIEMs.

[Read original article](https://securitylabs.datadoghq.com/articles/introducing-kangal-open-source-macos-forensics/){: .btn .btn-primary }
