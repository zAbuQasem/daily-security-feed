---
layout: post
title: "VOID (XWorm)"
date: 2026-12-29 00:00:00 +0300
categories: [RSS]
tags: [malware, rat, credentials, lateral-movement, cloud]
toc: true
---

VOID is a previously unreported .NET 10 remote access trojan targeting Linux and Windows that models its command protocol on XWorm but uses custom code and AES-GCM encryption. On Linux, it harvests SSH credentials from running processes, environment variables, and private key files (~/.ssh), then spreads laterally by SSH-ing to discovered targets and executing itself with a hop count limit. It exfiltrates browser data, crypto wallets, AI service logins (ChatGPT, Claude), and cloud/CI credentials (AWS, GCP, Docker, Kubernetes, GitHub, GitLab, npm, PyPI). The malware implements process renaming, VM/sandbox/debugger detection, systemd and crontab persistence on Linux, and comprehensive command capabilities including DDoS, clipboard hijacking, keylogging, and shellcode execution. The C2 at 23.155.44[.]149:7665 was distributing a Windows bundle since at least October 2026 with no prior public disclosure.

[Read original article](https://research.openanalysis.net/void/xworm/rat/worm/linux/dotnet/2026/12/29/void-xworm.html){: .btn .btn-primary }
