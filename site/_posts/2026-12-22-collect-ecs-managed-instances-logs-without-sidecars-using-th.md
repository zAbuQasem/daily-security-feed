---
layout: post
title: "Collect ECS Managed Instances logs without sidecars using the Datadog Agent"
date: 2026-12-22 00:00:00 +0300
categories: [RSS]
tags: [cloud, ecs, logging, infrastructure]
toc: true
---

Datadog Agent v7.87.0 adds native container log collection for AWS ECS Managed Instances using json-file log driver volumes, eliminating the need for dedicated sidecar log routers like FireLens. The Agent reads logs from container-local files mounted at /var/log/ecs/json-file and correlates them with ECS metrics and traces using automatic tags (task_arn, cluster_arn, service_name, etc.). Configuration requires enabling DD_LOGS_ENABLED and DD_LOGS_CONFIG_CONTAINER_COLLECT_ALL on the daemon task definition and setting logDriver to json-file on application containers, reducing operational complexity and improving observability correlation.

[Read original article](https://www.datadoghq.com/blog/ecs-managed-instances-log-collection/){: .btn .btn-primary }
