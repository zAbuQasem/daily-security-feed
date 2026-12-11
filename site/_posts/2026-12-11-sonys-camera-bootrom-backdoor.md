---
layout: post
title: "Sony's Camera BootROM Backdoor"
date: 2026-12-11 00:00:00 +0300
categories: [RSS]
tags: [hardware-security, firmware, dma-attack, reverse-engineering, camera]
toc: true
---

David Buchanan demonstrates complete compromise of Sony Alpha 7 IV cameras through multiple firmware and hardware security failures: an end-of-life unpatched Linux kernel with no IOMMU, no secure boot chain, and shared plaintext 32-bit authentication codes across all units. He builds a DMA attack using a commodity FPGA card (PCILeech) chained through a CFExpress adapter, exploiting the lack of IOMMU to achieve arbitrary memory access. By emulating an NVMe device via modified FPGA firmware, he gains physical PCIe DMA access and patches the camera's SSH daemon to obtain root shell access. The research exposes critical gaps in securing embedded systems and demonstrates how DMA attack commoditization now extends to consumer cameras.

[Read original article](https://www.da.vidbuchanan.co.uk/blog/sony-backdoor.html){: .btn .btn-primary }
