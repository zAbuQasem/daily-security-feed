---
layout: post
title: "Escaping the Lean web editor's sandbox"
date: 2026-12-22 12:00:00 +0300
categories: [RSS]
tags: [sandbox-escape, ipc, container, bubblewrap, lean]
toc: true
---

Trail of Bits discovered a sandbox escape in Lean's web editor where the Bubblewrap sandbox configuration omitted the `--unshare-ipc` flag, allowing separate user sessions to inherit the same IPC namespace. The researchers demonstrated the vulnerability by creating a System V message queue in one session and successfully reading its contents from another session via `/proc/sysvipc/msg` and direct IPC calls, proving cross-session message interception was possible. Lean patched the issue by adding `--unshare-ipc` to Bubblewrap's configuration to give each sandbox an isolated IPC namespace. The article also covers related bugs found in Con-leche, the standard library, and runtime components, illustrating the security distinction between proof correctness and safe code execution.

[Read original article](https://blog.trailofbits.com/2026/12/22/escaping-the-lean-web-editors-sandbox/){: .btn .btn-primary }
