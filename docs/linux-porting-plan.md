# Native Linux porting plan

## Phase 1 — Hardware documentation
- [x] Identify model, stock build and platform family.
- [x] Identify runtime-selected DTBO overlay.
- [x] Identify active panel from stock kernel command line.
- [ ] Complete Lenovo UFS and regulator analysis.
- [ ] Complete display power, bias and backlight analysis.
- [ ] Confirm touchscreen controller.
- [ ] Map PMIC regulators and critical GPIOs.
- [ ] Identify wireless, audio, sensors and camera hardware.

## Phase 2 — Upstream feasibility
- [ ] Map SM6225 drivers and bindings in current upstream Linux.
- [ ] Identify clocks, power domains, interconnects, pinctrl and PMIC support.
- [ ] Compare reference patches with upstream status.
- [ ] Document Lenovo-specific gaps.

## Phase 3 — Device tree and kernel
- [ ] Prepare minimal TB128XU DTS from verified Lenovo data.
- [ ] Validate DTS against schemas.
- [ ] Build kernel and DTB without writing to tablet.
- [ ] Review boot image format and boot-chain compatibility.

## Phase 4 — Recovery and controlled boot
- [ ] Establish and test device-specific recovery.
- [ ] Verify unlockability and AVB requirements.
- [ ] Plan controlled boot with rollback.
- [ ] Attempt boot only after explicit risk review.

## Phase 5 — Bring-up
- [ ] Console/early diagnostics; UFS and root filesystem.
- [ ] Display and touchscreen.
- [ ] USB, Wi-Fi and Bluetooth.
- [ ] Audio, sensors, GPU and cameras.
- [ ] Power management, suspend and thermals.

Current milestone: stock hardware and firmware investigation. No TB128XU-specific Linux build or successful boot yet.
