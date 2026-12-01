---
layout: post
title: "SPN Validation"
date: 2026-12-01 05:00:00 +0300
categories: [RSS]
tags: [kerberos, active-directory, authentication, red-team]
toc: true
---

Windows Server SPN Target Name Validation (SmbServerNameHardeningLevel registry policy) enforces that Kerberos and NTLM tickets present an SPN matching the target service, preventing attackers from reusing forged or relayed tickets intended for one SPN on another service. When enabled, the policy accepts tickets for the target's NetBIOS name, FQDN, U2U accounts, and loopback addresses, but rejects mismatched service classes (e.g., host/ instead of cifs/) with STATUS_ACCESS_DENIED and Event ID 551 logging. The article demonstrates a practical red team scenario where this policy broke standard ticket reuse attacks and shows how Titanis's SpnOverride feature with the ~= modifier enables workaround by modifying the transmitted SPN while preserving encryption key compatibility.

[Read original article](https://trustedsec.com/blog/spn-validation){: .btn .btn-primary }
