# Software reference notes

Hardware inspection: 13 December 2026. External software investigation: 15–16 December 2026.

The device reported software version 4.3.2 in the family app and on the post-reset registration screen. The iOS app reported version 3.0.0 (639). These identifiers do not establish the underlying OS or kernel version. No local shell, serial console session, storage backup or firmware modification was achieved during this investigation.

See [USB and boot](usb-and-boot.md), [network behaviour](network-behaviour.md), [factory reset](factory-reset.md) and [ownership and reuse](ownership-and-reuse.md) for detailed observations.

## Reference resources

- [Variscite DART-SD410 developer centre](https://dev.variscite.com/dart-sd410/)
- [DART-SD410 evaluation kits](https://variscite.com/system-on-module-som/qualcomm-snapdragon-410/dart-sd410-evaluation-kits/)
- [Variscite Yocto layer](https://github.com/varigit/meta-variscite-dart-sd410)
- [Variscite OpenEmbedded setup](https://github.com/varigit/dart-sd410-oe-setup)
- [Linux TI DSI-to-LVDS bridge driver](https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/bridge/ti-sn65dsi83.c)

These resources describe the module or individual components, not the KOMP-specific software configuration. Compatibility with the custom EV2b carrier has not been established.

## Verification status

| Item | Status |
| --- | --- |
| Original bootloader, OS, kernel and device tree | Unverified |
| Installed RAM and eMMC capacities | Unverified |
| Debug UART levels, baud rate and console availability | Unverified |
| USB topology and peripheral configuration | Partially observed; electrical routing and enumeration unverified |
| Boot verification and recovery mechanisms | Unverified; app-mediated factory reset tested separately |

See [component inventory](../hardware/components.md) and [test point markings](../hardware/test-points.md) for physical evidence.

## Firmware precautions

Reference-platform firmware is not necessarily compatible with a custom carrier board. Establish a verified backup and recovery method before making storage or firmware changes. Storage images may contain private data and are not included in this documentation.
