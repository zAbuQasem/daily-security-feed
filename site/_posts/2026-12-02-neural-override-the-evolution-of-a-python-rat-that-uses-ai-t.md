---
layout: post
title: "Neural Override: The Evolution of a Python RAT That Uses AI to Plan Its Own Attacks and Target SCADA Systems"
date: 2026-12-02 15:00:42 +0300
categories: [RSS]
tags: [rat, scada, ai, malware, ics]
toc: true
---

Neural Override is a Python-based RAT for Windows controlled via Telegram with an AI-powered autonomous attack loop that eliminates attacker interaction. The malware invokes OpenRouter's LLM API every 300 seconds—collecting hostname, OS, IP, running processes, and disk usage—to request optimal attack recommendations, then automatically executes the returned JSON-formatted plan via the same command dispatcher. Five builds tracked over one month evolved from 8 basic commands to 92 capabilities, with a 42-function leap in 24 hours suggesting AI-assisted code generation. The framework includes ransomware, DDoS, credential theft, persistence routines, and undiscovered SCADA targeting via a module named scada_commander.py that hasn't been found in the wild. This exemplifies CISA advisory AA26-231A's warnings about AI-generated exploitation scripts targeting industrial control systems.

[Read original article](https://unit42.paloaltonetworks.com/neural-override-ai-telegram-rat/){: .btn .btn-primary }
