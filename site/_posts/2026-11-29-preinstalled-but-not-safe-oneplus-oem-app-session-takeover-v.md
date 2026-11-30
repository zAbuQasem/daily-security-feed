---
layout: post
title: "Preinstalled but Not Safe. OnePlus OEM App Session Takeover Vulnerability"
date: 2026-11-29 23:00:00 +0300
categories: [RSS]
tags: [android, privilege-escalation, account-takeover, oem]
toc: true
---

OnePlus's OEM account application exports a content provider protected by an improperly-scoped permission (`com.oneplus.account.READ_ACCOUNT_INFO` lacks signature-level protection), allowing any untrusted app to query it without user interaction. The provider leaks `oldSecondaryToken` via the `get_account_oneplus_token` command—an authenticated OnePlus Cloud session token. Attackers can use this token to call cloud API endpoints and modify user data (e.g., update real names, access account info), achieving full account takeover. The fix is straightforward: enforce `protectionLevel="signature"` on the permission. The write-up includes solid reverse-engineering methodology (AI deobfuscation, Frida instrumentation) and working proof-of-concept code.

[Read original article](https://blog.doyensec.com/2026/11/30/oneplus-session-takeover.html){: .btn .btn-primary }
