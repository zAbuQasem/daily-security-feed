---
layout: post
title: "Securing APIs as a SaaS vendor at scale with Entra ID: A case study of Fortytwo Identity Universe – part 2"
date: 2026-12-20 13:27:25 +0300
categories: [RSS]
tags: [cloud, iam, api-security, saas, azure]
toc: true
---

This case study examines how Fortytwo manages API authorization at scale using Azure Entra ID app roles for a multi-tenant SaaS platform. The key technical finding is that changing an app role's value in Entra ID doesn't retroactively update tokens for customers who have already consented to the application—existing customers continue issuing old role values in JWTs. To work around this limitation, Fortytwo creates new roles with updated values while disabling old ones (marked deprecated), requiring API endpoints to accept both old and new role values indefinitely for backward compatibility. This approach preserves the ability to evolve authorization semantics while maintaining stable integrations for existing customers.

[Read original article](https://goodworkaround.com/2026/12/20/securing-apis-as-a-saas-vendor-at-scale-with-entra-id-a-case-study-of-fortytwo-identity-universe-part-2/){: .btn .btn-primary }
