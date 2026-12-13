# Progress log

## 2026-12-13 — Initial research baseline

### Observed/completed
- Target confirmed as Lenovo Tab M10 5G, TB128XU.
- Recorded stock build `TB128XU_S101018_250611_ROW`, Android 13 and kernel `4.19.157-perf+`.
- Extracted stock boot components and device-tree data for local analysis.
- Identified 37 DTBO overlays; runtime overlay index 29 and DTB index 8.
- Identified active panel string `hx83102p_boe_2k_video`.
- Located UFS host and PHY addresses in base DTB.
- Reviewed CHUWI AuPad SM6225 project as a platform reference; board-level differences exist.

### Pending
- Lenovo UFS fragment and regulator review.
- Full panel power/backlight review.
- Physical touchscreen controller confirmation.
- PMIC/regulator mapping.
- Verified recovery strategy.
- TB128XU-specific kernel build and Linux boot.

### Safety
No unlock, flash, erase, EDL/QFIL programming or partition modification has been performed.

Add dated sections for future work, recording commands, evidence, confidence and follow-up actions.
