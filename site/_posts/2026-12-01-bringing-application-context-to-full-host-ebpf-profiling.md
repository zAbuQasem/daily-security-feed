---
layout: post
title: "Bringing application context to full-host eBPF profiling"
date: 2026-12-01 00:00:00 +0300
categories: [RSS]
tags: [ebpf, observability, instrumentation, tracing, opentelemetry]
toc: true
---

Datadog and OpenTelemetry contributors standardized how applications share process and thread context with out-of-process eBPF profilers via two accepted OTEPs. Full-host eBPF profiling achieves system-wide coverage but historically lacks visibility into application context (trace IDs, span data, service metadata). The solution splits context into two layers: process context (rarely-changing resource attributes like service name and version via shared memory) and thread context (per-sample trace/span data via ELF thread-local storage), addressing distinct update rates and performance constraints. This enables profilers to correlate performance samples with OpenTelemetry traces and filter profiles by endpoint or business operation.

[Read original article](https://www.datadoghq.com/blog/engineering/ebpf-profiling-application-context/){: .btn .btn-primary }
