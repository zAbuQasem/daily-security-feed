---
layout: post
title: "Investigate unusual Bedrock activity after a LiteLLM compromise"
date: 2026-12-30 00:00:00 +0300
categories: [RSS]
tags: [supply-chain, cloud, credentials, detection, incident-response]
toc: true
---

LiteLLM gateway compromises (documented in March and October 2026) can expose long-lived AWS Bedrock API credentials, allowing attackers to bypass the gateway and invoke Bedrock directly, leaving no traces in gateway logs. Datadog provides detection methodology using Cloud SIEM anomaly detection (tracking unseen ASN/model combinations per IAM user) combined with metric correlation: comparing Bedrock invocations against LiteLLM incoming requests reveals unauthorized direct calls that bypass the gateway. By investigating CloudTrail events, checking deployment-level retries, and monitoring quota exhaustion via throttling metrics, teams can identify credential misuse and assess impact on application performance. The article covers practical incident response steps including credential revocation, session revocation, and secrets rotation.

[Read original article](https://www.datadoghq.com/blog/investigate-unusual-bedrock-activity/){: .btn .btn-primary }
