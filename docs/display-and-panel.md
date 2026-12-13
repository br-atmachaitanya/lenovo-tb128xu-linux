# Display and panel

Stock kernel command line:
```text
msm_drm.dsi_display0=qcom,mdss_dsi_hx83102p_boe_2k_video:
```

Current analysis identifies:
- HX83102P BOE panel
- 1200 × 2000, 60 Hz
- Four DSI lanes
- TE GPIO 81
- Reset GPIO 82

Still to inspect: complete power-on/off sequence, bias supplies and voltages, I/O supplies, backlight controller and enable GPIO, DSI timing and command sequence. CHUWI AuPad panel configuration must not be assumed to apply to Lenovo.
