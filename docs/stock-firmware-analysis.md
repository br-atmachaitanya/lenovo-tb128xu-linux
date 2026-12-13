# Stock firmware analysis

Investigated build: `TB128XU_S101018_250611_ROW`.

Stock boot image observations:
- Android boot header v2.
- Page size 4096 bytes.
- gzip-compressed ARM64 kernel.
- Stock kernel `4.19.157-perf+`.

Device-tree observations:
- 37 DTBO overlays extracted.
- Runtime DTBO index 29; runtime DTB index 8.
- Main DTB root includes `qcom,bengal`.
- Overlay 29 includes `qcom,khaje-idp` / `qcom,khaje` compatibility strings.

Firmware was analysed locally. Proprietary images and binaries are intentionally not included in this repository. Future entries should record firmware build, extraction tool/version, exact command, relevant property/node and whether evidence is static or runtime.
