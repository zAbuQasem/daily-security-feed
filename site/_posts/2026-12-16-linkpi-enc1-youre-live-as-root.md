---
layout: post
title: "LinkPi ENC1: You're live... as root"
date: 2026-12-16 23:00:00 +0300
categories: [RSS]
tags: [rce, embedded, authentication-bypass, php, firmware]
toc: true
---

Quarkslab disclosed two unauthenticated remote code execution vulnerabilities in LinkPi ENC1 video encoders (and ENC1v2/ENC1v3 variants) affecting firmware builds from 20231130 through the latest 20260930. The first vulnerability exploits /link/relay.php, an unauthenticated endpoint that uses PHP ReflectionClass to dynamically invoke arbitrary methods by parsing a URL parameter into class and method names. Because nginx and PHP-FPM are configured to run as root, any method invocation results in root-level code execution. The vulnerabilities are especially critical because these encoders are commonly deployed on networks for years without updates, run Linux as root with minimal monitoring, and are trusted by infrastructure; successful compromise provides an ideal network foothold. The researchers recovered all firmware versions from public sources, allowing precise vulnerability timeline tracking.

[Read original article](http://blog.quarkslab.com/linkpi-enc1-youre-live-as-root.html){: .btn .btn-primary }
