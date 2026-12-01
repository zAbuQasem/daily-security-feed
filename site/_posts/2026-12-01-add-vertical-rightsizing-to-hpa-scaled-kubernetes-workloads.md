---
layout: post
title: "Add vertical rightsizing to HPA-scaled Kubernetes workloads"
date: 2026-12-01 00:00:00 +0300
categories: [RSS]
tags: [kubernetes, infrastructure, autoscaling, resource-management]
toc: true
---

Datadog's Kubernetes Autoscaling feature addresses a fundamental conflict between Vertical Pod Autoscaler (VPA) and Horizontal Pod Autoscaler (HPA): when VPA lowers CPU/memory requests, utilization percentage rises, incorrectly triggering HPA scale-outs despite unchanged actual usage. The solution coordinates both scalers by having VPA apply only vertical changes while HPA manages replicas, using workload characteristics (replica count, existing HPA, CPU spikiness) to recommend appropriate scaling modes. Stepped scale-down gradually reduces resource requests in small increments to mitigate performance risks from large reductions.

[Read original article](https://www.datadoghq.com/blog/vertical-rightsizing/){: .btn .btn-primary }
