---
layout: post
title: "Open sourcing PG Proxy: How we proxy 4 trillion queries a month"
date: 2026-12-01 00:00:00 +0300
categories: [RSS]
tags: [postgres, infrastructure, tooling, database]
toc: true
---

Datadog open-sourced PG Proxy, a production-grade PostgreSQL proxy written in Go that consolidates connection pooling, traffic routing, and load balancing. PG Proxy implements transaction-level connection pooling with support for named prepared statements across pooled connections—a feature PgBouncer lacked until version 1.21.0. It scales horizontally and vertically, processes 4 trillion messages monthly at Datadog, integrates with platform authentication and configuration services, and includes load-shedding mechanisms to protect existing connections under overload. The proxy replaces coordination across multiple tools (PgBouncer, HAProxy, Envoy) with a single access layer for managing database endpoints and authentication centrally.

[Read original article](https://www.datadoghq.com/blog/open-source-pg-proxy/){: .btn .btn-primary }
