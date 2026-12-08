---
layout: post
title: "Racing past HTTPS-First"
date: 2026-12-08 14:28:00 +0300
categories: [RSS]
tags: [race-condition, https, chrome, browser-security]
toc: true
---

A race condition in Chrome 157's HTTPS-Upgrades interceptor allows bypassing the browser's default HTTPS-First policy to force arbitrary HTTP navigations without warnings. The vulnerability stems from a logic mismatch: the interceptor checks whether a pending back/forward entry exists in the tab's controller, while the warning throttle checks the navigation's own transition type. By orchestrating a back/forward navigation in an iframe while triggering a main-frame navigation to the same HTTP URL, an attacker creates a window where the interceptor skips the HTTPS upgrade but the throttle sees no warning-triggering condition, allowing plain HTTP loads. This reopens downgrade attacks on HTTP-only origins and affects any page able to control a browsing context. PortSwigger provides a full exploit chain demonstrating credential exfiltration from a trusted HTTP subdomain, with a simple fix: checking the navigation's own transition type instead of the shared pending entry.

[Read original article](https://portswigger.net/research/racing-past-https-first){: .btn .btn-primary }
