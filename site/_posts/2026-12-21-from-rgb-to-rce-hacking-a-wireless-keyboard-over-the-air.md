---
layout: post
title: "From RGB to RCE: Hacking a Wireless Keyboard Over the Air"
date: 2026-12-21 12:00:00 +0300
categories: [RSS]
tags: [wireless, rce, crypto, buffer-overflow, iot]
toc: true
---

A fully remote attack chain against mass-market wireless keyboards combines three vulnerability classes to achieve code execution on the microcontroller. The attack exploits weaknesses in AES-CTR encryption (the keyboard uses the FIPS-197 example key; counter blocks reuse the same keystream across 128 possible values due to fixed initialization; plaintext is largely known from magic bytes and idle-state reports) to passively recover encrypted HID packets via radio sniffing. An unauthenticated VIA configuration protocol handler processes raw HID frames without checking their origin, allowing remote injection of configuration commands. Finally, a stack buffer overflow in the dynamic_keymap_get_buffer opcode (unbounded 255-byte copy into a 32-byte stack buffer) overwrites the saved return address, achieving arbitrary code execution on the keyboard's firmware. The technique demonstrates that wireless peripherals pose a significant supply-chain and physical security risk and applies broadly to other keyboards and devices using similar protocols and microcontrollers.

[Read original article](https://spaceraccoon.dev/from-rgb-to-rce-wireless-keyboard/){: .btn .btn-primary }
