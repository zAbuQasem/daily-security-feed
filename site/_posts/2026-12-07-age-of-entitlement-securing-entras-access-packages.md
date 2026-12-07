---
layout: post
title: "Age of Entitlement: Securing Entra's access packages"
date: 2026-12-07 00:00:00 +0300
categories: [RSS]
tags: [cloud, azure, entra, privilege-escalation, detection]
toc: true
---

Part three of Datadog's research on Azure Entra ID access packages, concluding their series on how attackers can abuse entitlement management configurations for privilege escalation to admin roles. The article provides defensive guidance: limit ID Governance role assignments, segment catalogs by privilege level to reduce blast radius, require approval and lifecycle reviews for sensitive packages, avoid dynamic groups with user-configurable filters (which can grant unintended eligibility), and carefully configure connected organizations to prevent external user exploitation. Organizations should audit their entitlement management configurations, implement these controls, monitor access package modifications, and have response procedures ready for detecting and removing malicious access packages and ID Governance assignments.

[Read original article](https://securitylabs.datadoghq.com/articles/entra-access-packages-part-3-security/){: .btn .btn-primary }
