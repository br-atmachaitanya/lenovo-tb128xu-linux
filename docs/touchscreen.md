# Touchscreen

## Status: controller not confirmed

Overlay 29 contains SPI touchscreen candidates:
- Himax (`himax,hxcommon`)
- Novatek (`novatek,NVT-ts-spi`)

Their presence does not establish which controller is physically fitted or active. Vendor files include Novatek firmware filenames, but firmware presence alone is not proof of the installed controller.

Next evidence: inspect full SPI fragments, Android runtime input devices, driver bindings and kernel probe logs. Confirm controller and firmware pairing before evaluating Linux driver support. Do not publish proprietary firmware blobs.
