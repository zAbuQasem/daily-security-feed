---
layout: post
title: "Age of Entitlement: Attacking Entra's access packages"
date: 2026-12-01 00:00:00 +0300
categories: [RSS]
tags: [privilege-escalation, cloud, iam, entra]
toc: true
---

This Datadog Security Labs article demonstrates privilege escalation attacks against Microsoft Entra's entitlement management system. Attackers with access to a compromised user holding direct eligibility in an access package policy can bypass approval controls and request privileged resources (e.g., Exchange Administrator role) through the My Access portal, gaining immediate escalation without administrative intervention. The article details indirect eligibility attacks where adversaries without direct access can still become eligible for sensitive packages by manipulating group memberships, exploiting dynamic group filters, or leveraging owned agent identities as escalation vectors. These attack paths highlight how identity access management misconfigurations—particularly missing approval requirements and overly broad eligibility policies—create privilege escalation opportunities in enterprise cloud environments.

[Read original article](https://securitylabs.datadoghq.com/articles/entra-access-packages-part-2-escalations/){: .btn .btn-primary }
