---
layout: post
title: "It’s about time"
date: 2026-12-04 12:32:52 +0300
categories: [RSS]
tags: [detection, cloud, logging, windows, blue-team]
toc: true
---

This defensive research explores timing issues in security event detection within Microsoft's cloud logging infrastructure. The article traces event lifecycle from local generation (TimeGenerated) through cloud ingestion (_TimeReceived) to final availability ($IngestionTime), highlighting how clock skew and processing delays affect detection logic. Using NtMapViewOfSection events as an example, the authors demonstrate that events can arrive 42+ minutes out-of-order and that understanding these temporal gaps is critical for correlating security events accurately. The research documents changes in Microsoft's logging behavior and provides practical guidance for detection engineers building rules against cloud-ingested telemetry.

[Read original article](https://falconforce.nl/its-about-time/){: .btn .btn-primary }
