---
layout: post
title: "Registered Is Not Trusted: One-Click Account Takeovers Through MCP OAuth"
date: 2026-12-01 13:00:00 +0300
categories: [RSS]
tags: [oauth, account-takeover, mcp, authentication, ai-security]
toc: true
---

Salt Labs identified critical OAuth implementation flaws in MCP (Model Context Protocol) servers belonging to major social networks, payment services, and cloud collaboration platforms, affecting hundreds of millions of users. The vulnerabilities stem from MCP's design requirement for Dynamic Client Registration (DCR) to support one-click server connections, which conflicts with traditional OAuth security practices: servers fail to properly validate redirect URIs per-client and don't enforce per-client consent, allowing attackers to initiate malicious OAuth flows. An attacker can send a victim a single crafted link; when clicked, it completes an authorization flow with no authentication required, granting the attacker full access to perform any action on the victim's account (data theft, payment/advertising control, etc.). The root cause is not OAuth itself but its misimplementation in the MCP context—specifically inadequate client vetting, redirect URI validation, and CSRF protection at the consent step. The researchers believe similar issues exist across many MCP server implementations and published guidance to help both implementers and users avoid these flaws.

[Read original article](https://salt.security/blog/registered-is-not-trusted-one-click-account-takeovers-through-mcp-oauth){: .btn .btn-primary }
