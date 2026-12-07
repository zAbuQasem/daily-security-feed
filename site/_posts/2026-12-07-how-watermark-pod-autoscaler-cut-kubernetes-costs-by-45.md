---
layout: post
title: "How Watermark Pod Autoscaler cut Kubernetes costs by 45%"
date: 2026-12-07 00:00:00 +0300
categories: [RSS]
tags: [kubernetes, infrastructure, devops, autoscaling, cost-optimization]
toc: true
---

Datadog reduced Kubernetes costs by 44.8% for a storage-bound service by tuning its Watermark Pod Autoscaler and implementing two internal systems: Flux, a client-side gRPC load balancer that scores replicas by real-time load and health to distribute requests evenly, and FLASh, an adaptive load shedder that rejects requests when CPU or disk pressure rises, preventing overload before new replicas start. The core technical challenge was that disk I/O, not CPU, became the capacity constraint after deploying load balancing, requiring autoscaling signals to react to multiple resource types. By spreading load more evenly and enabling graceful degradation through request shedding, the team safely lowered the autoscaler's replica floor while handling 27.8% more request volume.

[Read original article](https://www.datadoghq.com/blog/how-watermark-pod-autoscaler-cut-kubernetes-costs-by-45/){: .btn .btn-primary }
