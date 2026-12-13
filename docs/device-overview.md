# Device overview

Target: Lenovo Tab M10 5G, TB128XU; 4 GB RAM; Android 13; stock build `TB128XU_S101018_250611_ROW`; Snapdragon 680 / SM6225 family; Adreno 610; ARM64; stock kernel `4.19.157-perf+`.

Observed boot properties:
```text
androidboot.vbmeta.device_state=locked
androidboot.verifiedbootstate=green
veritymode=enforcing
ro.boot.dtbo_idx=29
ro.boot.dtb_idx=8
ro.boot.hardware=qcom
ro.product.model=Lenovo TB128XU
```

Kernel command-line observations:
```text
androidboot.hwboardid=P89990AA1
hwversion=89990_1_13
androidboot.dtbo_idx=29
androidboot.dtb_idx=8
msm_drm.dsi_display0=qcom,mdss_dsi_hx83102p_boe_2k_video:
```

These are observations from the investigated stock build; re-check on other units and firmware versions.
