---
layout: post
title: "Bypass any CSP with iframes"
date: 2027-01-01 00:00:00 +0300
categories: [RSS]
tags: [csp, browser-security, xss, chrome, 0-day]
toc: true
---

A universal CSP bypass in Chrome exploits the browser's policy container inheritance mechanism for local-scheme documents (about:srcdoc). When navigating an iframe with srcdoc to an external URL and back through session history, Chrome incorrectly inherits the parent's CSP instead of restoring from history, allowing arbitrary script execution despite script-src 'none'. The technique requires only HTML injection and an iframable target page; the researcher developed a CTF challenge demonstrating practical exploitation. Google initially rated this S2 severity but the researcher argues it warrants S1 given the universal applicability and minimal prerequisites.

[Read original article](https://lab.ctbb.show/research/csp-bypass-0day){: .btn .btn-primary }
