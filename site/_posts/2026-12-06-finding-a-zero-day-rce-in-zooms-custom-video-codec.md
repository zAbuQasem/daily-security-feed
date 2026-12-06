---
layout: post
title: "Finding a zero-day RCE in Zoom's custom video codec"
date: 2026-12-06 11:14:24 +0300
categories: [RSS]
tags: [rce, 0-day, zoom, buffer-overflow, video-codec]
toc: true
---

A buffer overflow in Zoom's custom H.264 video decoder (zlt.dll) allows unauthenticated remote code execution. The vulnerability exists in the FrameInit function: SPS frames use a hardcoded 5120-byte buffer, while subsequent frames allocate 2×Width×Height bytes. An attacker can trigger underallocation by sending a valid SPS frame with 1×1 dimensions, then overflow the buffer with a malicious frame containing a crafted vtable pointer and shellcode. Exploitation requires the "Scalable Video Coding" setting enabled (server-controlled). The researcher demonstrated working proof-of-concept code achieving RCE on Linux with arbitrary command execution. The vulnerability remains unpatched.

[Read original article](https://mrbruh.com/zoom/){: .btn .btn-primary }
