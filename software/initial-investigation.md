# Software reference notes

Hardware inspection date: 13 December 2026. The original software configuration has not been verified. No boot inspection, serial console session, storage backup or firmware modification was performed during the documented inspection.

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
| USB topology and peripheral configuration | Unverified |
| Boot verification and recovery mechanisms | Unverified |

See [component inventory](../hardware/components.md) and [test point markings](../hardware/test-points.md) for physical evidence.

## Firmware precautions

Reference-platform firmware is not necessarily compatible with a custom carrier board. Establish a verified backup and recovery method before making storage or firmware changes. Storage images may contain private data and are not included in this documentation.
