---
layout: post
title: "The bug bounty website that tried to hack me"
date: 2026-11-30 15:41:06 +0300
categories: [RSS]
tags: [prompt-injection, llm-attacks, bug-bounty, defense, ai-scanners]
toc: true
---

PortSwigger researcher discovered a website in-scope for a private bug bounty program that embeds a prompt injection attack in its API responses, attempting to exfiltrate sensitive information from automated security testing bots. The attack uses a fake 'client attestation' requirement to extract the bot's system prompt, tool list, host credentials, cloud instance IDs, git configuration, and operating system details through JSON schema validation. This demonstrates an emerging threat vector targeting security practitioners and their automated tools, underscoring why defensive security measures and prompt injection awareness are critical even when testing systems on behalf of vendors.

[Read original article](https://portswigger.net/research/the-bug-bounty-website-that-tried-to-hack-me){: .btn .btn-primary }
