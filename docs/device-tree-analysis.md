# Device-tree analysis

Local analysis paths (not committed firmware files):
- Main DTB: `boot_analysis/main_device_tree.dts`
- Kernel config: `boot_analysis/kernel.config`
- Extracted overlays: `dtbo_analysis/dts/overlay_00.dts` through `overlay_36.dts`
- Selected overlay: `dtbo_analysis/dts/overlay_29.dts`

The main DTB root reports Bengal compatibility. Overlay 29 reports:
```dts
model = "Qualcomm Technologies, Inc. KHAJE IDP nopmi";
compatible = "qcom,khaje-idp", "qcom,khaje", "qcom,idp";
```

Next: inspect Lenovo UFS host/PHY fragments, DSI and panel power fragments, touchscreen SPI nodes, PMIC regulators and GPIO mappings. Treat alternative nodes carefully and correlate static DT data with runtime properties. Do not create a board DTS by copying another manufacturer's file.
