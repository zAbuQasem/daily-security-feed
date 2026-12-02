---
layout: post
title: "Hacking MCP Servers with Burp Suite"
date: 2026-11-30 17:48:27 +0300
categories: [RSS]
tags: [mcp, api-security, tooling, burp-suite, assessment]
toc: true
---

This article provides a detailed methodology for security testing MCP (Model Context Protocol) servers using Burp Suite, an emerging protocol enabling AI agents to access external resources and tools. MCP servers typically communicate via Server-Sent Events (SSE) over Streamable HTTP, which creates testing challenges since Burp's automated tools (Intruder, Scanner) have limited SSE support. The authors document these constraints and demonstrate that MCP can be tested like conventional APIs, particularly when servers return application/json instead of text/event-stream responses. They release a Python script that uses the MCP library to enumerate and exercise MCP primitives (resources, tools, prompts) and generate requests for manual testing in Burp's Repeater, with examples covering multiple MCP protocol versions. The guide is timely as MCP integration into LLM applications is accelerating.

[Read original article](https://blog.includesecurity.com/2026/11/hacking-mcp-servers-with-burp-suite/){: .btn .btn-primary }
