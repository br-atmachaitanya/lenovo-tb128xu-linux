# Lenovo TB128XU Linux

Research towards native Linux support for the **Lenovo Tab M10 5G (TB128XU)**, based on the Qualcomm Snapdragon 680 / SM6225 platform.

> **Status: stock hardware and firmware investigation. No successful Linux build or boot has been demonstrated on this tablet.** This repository is research documentation, not an installation guide or bootable image.

## Goals
- Document TB128XU hardware and stock software.
- Investigate the device-specific boot chain, device tree, regulators, UFS, display and input.
- Evaluate upstream Linux and related SM6225 work.
- Develop a device-specific kernel and device tree if feasible.
- Establish a verified recovery route before experimental booting or flashing.

## Device under investigation

| Item | Finding |
|---|---|
| Product / model | Lenovo Tab M10 5G / TB128XU |
| RAM | 4 GB |
| Android | 13 |
| Stock build | `TB128XU_S101018_250611_ROW` |
| SoC family | Snapdragon 680 / SM6225 (Bengal/Khaje family) |
| GPU | Adreno 610 |
| Stock kernel | `4.19.157-perf+` |
| Architecture | ARM64 |
| Page size | 4 KB |
| Observed bootloader state | Locked |
| Verified Boot | Green; verity enforcing |
| Runtime DTBO / DTB index | 29 / 8 |
| Active panel identifier | `qcom,mdss_dsi_hx83102p_boe_2k_video` |

These observations relate to the investigated TB128XU stock build. Other revisions may differ.

## Findings so far

### Boot and device tree
- Stock boot image, kernel, ramdisk and device-tree data were extracted for local read-only analysis.
- Android boot header v2; 4096-byte page size; gzip-compressed kernel.
- 37 DTBO overlays were extracted; runtime overlay index is 29.
- Main DTB identifies a Bengal-compatible root; overlay 29 identifies a Khaje IDP-compatible board. These names should be interpreted in Qualcomm platform context, not assumed to be contradictory.

### Display
The stock kernel command line identifies `hx83102p_boe_2k_video`. Current analysis indicates 1200 × 2000 at 60 Hz, four DSI lanes, TE GPIO 81 and reset GPIO 82. Full power, bias and backlight details remain under investigation.

### Touchscreen
The selected overlay contains Himax and Novatek SPI candidates. Their presence does not prove which controller is physically installed or active. Runtime identification is pending.

### UFS
The base DTB contains a UFS host at `0x4804000` and PHY at `0x4807000`; both are disabled in the base tree. Lenovo overlay configuration, reset and regulator requirements need further review.

### Reference project
The CHUWI AuPad project is a useful SM6225/Khaje platform reference, but its board DTS is not interchangeable with TB128XU. Its panel and touchscreen differ. Validate all Lenovo GPIOs, regulators and peripherals independently.

## Not yet demonstrated
- TB128XU-specific mainline kernel build or successful Linux boot.
- Linux display, touchscreen or UFS operation.
- Wi-Fi, Bluetooth, audio, cameras, sensors or GPU acceleration.
- A tested bootloader unlock or unbrick/recovery procedure.

## Safety
No bootloader unlock, partition flash, erase, EDL/QFIL programming or partition modification has been performed in this investigation. Do not flash or erase based on this research. Establish and verify a TB128XU-specific recovery route before any experimental boot.

Do not treat TB128FU firmware, device trees or instructions as TB128XU-compatible.

## Repository
- `docs/` — investigation notes and roadmap
- `research/` — device-tree and kernel research
- `scripts/` — reproducible, non-destructive analysis helpers

Read [CONTRIBUTING.md](CONTRIBUTING.md) before contributing. Do not upload proprietary firmware, vendor binaries, secrets, personal data or material without redistribution rights.

This is an independent community research effort, not an official Lenovo or Qualcomm project.
