---
layout: post
title: "Pwned as intended: weaponizing documentation at scale"
date: 2026-12-12 17:00:00 +0300
categories: [RSS]
tags: [xss, cloud, caching, response-smuggling, infrastructure]
toc: true
---

This PortSwigger research reveals a class of infrastructure misconfigurations in AWS S3, Wasabi, Akamai, and proxy services enabling chained attacks. AWS S3 and Wasabi allow HTTP query parameters to override response headers (response-content-type, response-refresh, etc.); when combined with old AngularJS gadgets or Varnish caching that excludes these parameters from cache keys, attackers can convert files into cached XSS payloads, trigger open redirects, or enable response smuggling. The research demonstrates a novel methodology using Google BigQuery header analysis, Param Miner discovery, and an autonomous AI agent loop to automatically identify and validate these misconfigurations at scale across multiple high-value targets.

[Read original article](https://portswigger.net/research/pwned-as-intended){: .btn .btn-primary }
