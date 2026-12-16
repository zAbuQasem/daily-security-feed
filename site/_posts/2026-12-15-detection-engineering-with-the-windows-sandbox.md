---
layout: post
title: "Detection Engineering with the Windows Sandbox"
date: 2026-12-15 20:40:06 +0300
categories: [RSS]
tags: [detection-engineering, blue-team, windows, lab-setup, tooling]
toc: true
---

A practical guide to using Windows Sandbox as an isolated lab environment for detection engineering. The article walks through configuring .wsb XML configuration files to mount shared folders, enable networking, and auto-run installation scripts, then deploys Sysmon and Elastic EDR agents into the sandbox for testing detection capabilities. The approach leverages Hyper-V's internal virtual network to connect the sandbox to backend infrastructure (e.g., Elasticsearch running in Docker), enabling security engineers to safely execute test cases like Atomic BOF harnesses and collect telemetry to validate detection rules in an ephemeral, risk-free environment. This methodology is practical for teams building and validating behavioral detections without infrastructure overhead.

[Read original article](https://rastamouse.me/detection-engineering-wsb/){: .btn .btn-primary }
