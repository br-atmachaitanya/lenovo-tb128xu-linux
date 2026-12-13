# UFS storage

The base device tree contains a UFS host controller at `0x4804000` and UFS PHY at `0x4807000`. Both are disabled in the base tree; the selected overlay must be examined to establish Lenovo's configuration.

Open questions: overlay enablement, reset GPIO, regulator supplies and voltage ranges, clocks, resets, interconnects, power domains, and compatibility with upstream SM6225 UFS controller/PHY drivers.

Do not copy GPIOs, regulator names or voltage values from CHUWI or another board without Lenovo-specific evidence.
