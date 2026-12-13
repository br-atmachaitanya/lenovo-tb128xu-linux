# Hardware identification

| Subsystem | Current finding | Remaining work |
|---|---|---|
| SoC | Snapdragon 680 / SM6225 family; Bengal/Khaje identifiers | Map exact upstream support |
| GPU | Adreno 610 | Verify Linux driver and firmware path |
| Display | HX83102P BOE from stock kernel command line | Full power and backlight sequence |
| Touchscreen | Himax and Novatek SPI candidates in overlay | Confirm physical/runtime controller |
| Storage | UFS host and PHY nodes in base DTB | Lenovo overlay, reset and supplies |
| PMIC | Overlay PMIC ID `0x2d` | Complete regulator mapping |
| Wireless | Not yet documented | Identify chipset, bus, firmware and power |
| Audio/camera/sensors | Not yet fully documented | Inspect selected overlay and vendor configuration |

A node in a device tree does not by itself prove that hardware is physically populated or active.
