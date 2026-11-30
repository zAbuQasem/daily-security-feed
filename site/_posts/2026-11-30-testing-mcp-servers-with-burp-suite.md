---
layout: post
title: "Testing MCP Servers with Burp Suite"
date: 2026-11-30 17:48:27 +0300
categories: [RSS]
tags: [mcp, api-security, testing-methodology, defensive, burp-suite]
toc: true
---

This article provides a technical guide for security assessment of MCP (Model Context Protocol) servers using Burp Suite. MCP enables language models to access external resources, tools, and prompts via JSON-RPC over transports including Streamable HTTP with Server-Sent Events. The authors detail challenges in testing MCP with Burp—automated tools like Intruder and Scanner lack SSE support, and content-type handling varies (application/json vs text/event-stream) depending on framework and MCP specification version. The article includes a Python script that uses the MCP client library to enumerate and invoke server primitives, populating Burp's proxy history with requests for manual testing in Repeater. As MCP adoption grows with AI agent integration, this defensive methodology addresses a gap in existing security testing tools and frameworks.

[Read original article](https://blog.includesecurity.com/2026/11/testing-mcp-servers-with-burp-suite/){: .btn .btn-primary }
