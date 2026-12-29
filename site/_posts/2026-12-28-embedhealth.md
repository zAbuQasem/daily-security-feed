---
layout: post
title: "EmbedHealth"
date: 2026-12-28 00:00:00 +0300
categories: [RSS]
tags: [malware, botnet, persistence, evasion, dotnet]
toc: true
---

EmbedHealth is a .NET 8 Windows botnet that automates viewbot fraud by spawning hidden Electron browser instances to stream Kick.com channels. The malware comprises five components: an Agent that manages players and polls C2 for channel lists, a Supervisor watchdog that restarts crashes, a Rescue service running as LocalSystem that restores missing binaries from signed manifests, a Seed installer, and a Bootstrap component offering remote shell execution via PowerShell/cmd. All ten builds (first seen August 2026) were delivered by Amadey, use the same C2 endpoint and RSA-signed update scheme, employ multiple persistence mechanisms (scheduled tasks, Run keys, registry Load values), and include defender/AppLocker log exfiltration and Mark of the Web deletion for evasion.

[Read original article](https://research.openanalysis.net/embedhealth/viewbot/bot/dotnet/amadey/2026/12/28/embedhealth.html){: .btn .btn-primary }
