---
layout: post
title: "WebRTC card skimmer targets furniture stores through RenCommerce's CDN"
date: 2026-12-18 00:00:00 +0300
categories: [RSS]
tags: [supply-chain, skimmer, webrtc, magecart, ecommerce]
toc: true
---

An attacker gained write access to RenCommerce's S3 bucket and injected obfuscated JavaScript into the jQuery file served from their CDN since November 25, affecting 79+ furniture stores. The injected ChatSDK loader uses a MutationObserver to detect the checkout page's "Place order" button, then establishes a direct WebRTC peer connection (no signalling server) to attacker infrastructure at 187.52.42.25:40000 using hardcoded SDP offers and ICE credentials. A second-stage skimmer is delivered over WebRTC data channels (evading HTTP-based monitoring and CSP connect-src rules) and exfiltrates card numbers, expiry dates, CVVs, and customer details on hover or click. The attack remains active as of December 18; RenCommerce has not yet patched the CDN. This WebRTC technique mirrors earlier campaigns in PaperCut, jsDelivr, and recent attacks on Lowe's and UserWay, suggesting coordinated or copycat threat actors reusing the infrastructure at 187.52.42.25.

[Read original article](https://sansec.io/research/rencommerce-webrtc-skimmer){: .btn .btn-primary }
