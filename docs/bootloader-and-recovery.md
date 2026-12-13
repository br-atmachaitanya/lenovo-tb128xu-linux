# Bootloader and recovery

Observed stock state:
```text
androidboot.vbmeta.device_state=locked
androidboot.verifiedbootstate=green
veritymode=enforcing
```

The Android OEM unlocking option was visible, but actual unlockability and the device-specific process have not been established.

No unlock, flash, erase, EDL/QFIL programming or partition modification has been performed in this investigation.

Before experimental boot: establish exact TB128XU partition layout and boot-chain behaviour; verify a complete stock restoration route; understand AVB, rollback protection and slot behaviour; preserve required stock partitions; and review every write operation. Do not apply TB128FU or CHUWI instructions without independent validation.
