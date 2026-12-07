---
layout: post
title: "Is Parquet good enough for your logs? Benchmarking cold search on S3"
date: 2026-12-07 00:00:00 +0300
categories: [RSS]
tags: [observability, performance, cloud, benchmarking]
toc: true
---

This benchmark compares log search engines querying 1 billion OpenTelemetry logs (41 GB Parquet) on S3 under cold conditions, testing 57 real-world queries. Datadog BYOC achieved 15x faster results than DuckDB on sorted Parquet, 12x faster than OpenSearch, and 2.6x faster than ClickHouse. The article quantifies why indexing outperforms unindexed Parquet at scale—downloading 28 TB from S3 requires 930 GB/s bandwidth and millions of GET requests; beyond approximately 130 monthly cold searches, indexed solutions become cost-competitive despite higher storage overhead, with reproducible methodology and open-source dataset published in SearchBench.

[Read original article](https://www.datadoghq.com/blog/log-search-engine-benchmark/){: .btn .btn-primary }
