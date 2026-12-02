---
layout: post
title: "Pushing the Boundaries of PPL: EDR Tampering via PPLhost"
date: 2026-12-01 23:00:43 +0300
categories: [RSS]
tags: [edr, windows, defense-evasion, privilege-escalation, ppl]
toc: true
---

Palo Alto Networks Unit 42 discovered two novel techniques to bypass Windows Protected Process Light (PPL) protections on EDR agents and LSASS. 'Bring Your Own Vulnerable Service DLL' (BYOVSDLL) downgrades a service to a vulnerable version, enabling code execution as PPL and EDR tampering. 'Custom Service Routine' leverages a customized service entry point to dump LSASS memory and steal credentials. Both techniques require administrative privileges but demonstrate how service mechanics can be exploited to circumvent PPL isolation, which is designed to protect critical security processes even after admin compromise. The research includes a working PoC (PPLhost) and provides threat hunters with insight into detecting service tampering.

[Read original article](https://unit42.paloaltonetworks.com/bypassing-windows-ppl-pplhost/){: .btn .btn-primary }
