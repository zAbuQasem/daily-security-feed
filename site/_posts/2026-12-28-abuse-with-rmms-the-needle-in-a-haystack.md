---
layout: post
title: "Abuse With RMMs: The Needle in a Haystack"
date: 2026-12-28 15:00:14 +0300
categories: [RSS]
tags: [threat-hunting, rmm-abuse, detection, malware, living-off-the-land]
toc: true
---

Unit 42 analyzes how attackers abuse legitimate RMM tools (ScreenConnect, AnyDesk) to establish persistence while evading detection. The article examines two active intrusions: CL-CRI-1313, a financially motivated campaign distributing trojanized software that installs rogue ScreenConnect clients to deploy Digger (a previously unknown RAT for cryptomining and credential theft), and CL-UNK-1332, a government web server compromise in Southeast Asia using RMM as a fallback channel. The authors provide a practical four-layer detection framework—Context, Delivery, Hiding, Impact—that correlates behavioral anomalies across multiple layers to distinguish legitimate RMM use from abuse, with specific hunting guidance for each layer.

[Read original article](https://unit42.paloaltonetworks.com/rmm-abuse-threat-hunting/){: .btn .btn-primary }
