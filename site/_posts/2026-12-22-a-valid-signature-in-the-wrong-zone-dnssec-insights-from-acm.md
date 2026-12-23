---
layout: post
title: "A Valid Signature in the Wrong Zone: DNSSEC Insights From ACM CCS 2026, DNS-OARC 47 and IETF 127"
date: 2026-12-22 23:00:48 +0300
categories: [RSS]
tags: [dns, dnssec, cache-poisoning, infrastructure, cve]
toc: true
---

A formal analysis of 10 DNSSEC RFCs using Tamarin and ProVerif reveals a cross-zone wildcard cache poisoning vulnerability where a signed child zone's registrant exploits RFC interactions in the resolver cache to inject forged answers for nonexistent parent-zone names with the authenticated data bit set. The attack exploits RFC 4034's Labels field bounds check and RFC 4035's lack of zone-boundary validation combined with RFC 8198's aggressive NSEC synthesis—requiring only three queries and no on-path position or key compromise. BIND, Knot Resolver, PowerDNS Recursor, and Unbound were affected (CVE-2026-11721, CVE-2026-44690, CVE-2026-52688); a May 2026 scan found 3,742 of 62,618 validating open resolvers (6%) potentially vulnerable, with 51 TLDs exposing attack vectors.

[Read original article](https://unit42.paloaltonetworks.com/dnssec-insights-acm-ccs-2026/){: .btn .btn-primary }
