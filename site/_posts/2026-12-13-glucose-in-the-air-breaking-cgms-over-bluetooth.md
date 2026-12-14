---
layout: post
title: "Glucose in the Air: Breaking CGMs Over Bluetooth"
date: 2026-12-13 23:00:00 +0300
categories: [RSS]
tags: [medical-iot, ble, reverse-engineering, hardcoded-credentials, iot-security]
toc: true
---

Doyensec researchers reverse-engineered Sibionics GS3 and Sinocare iCan i3 continuous glucose monitors to uncover critical security flaws. Both devices rely on BLE Just Works pairing (providing no MITM protection) combined with proprietary application-layer encryption using identical hardcoded RC4 keys embedded in Android apps. By unpacking the vendor apps using Frida hooks to bypass anti-debugging checks and dump DEX files from memory, researchers extracted the encryption keys and protocol details, enabling them to construct unofficial clients that pair with sensors and read glucose measurements without authentication. The root cause is security-by-obscurity: sensors cannot verify the identity of connecting clients, allowing attackers to impersonate the official app and access sensitive medical data or potentially cause harm by injecting false readings. Libre 3 Plus and Dexcom G7 were found to be more secure.

[Read original article](https://blog.doyensec.com/2026/12/14/breaking-cgms-over-bluetooth.html){: .btn .btn-primary }
