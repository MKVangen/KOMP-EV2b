# USB and boot investigation

Test dates: 15–16 December 2026. Hardware: EV2b Main rev 03, DART-SD410 rev 1.01. Reported device software: 4.3.2.

## Scope

External interfaces were examined for local console and removable-media boot accessibility without modifying the installed firmware. The results describe a single unit, tested with its original software. They do not establish the capabilities of every EV2b revision or firmware build.

## External controls and keyboard

The rotary control switches the display off at its counter-clockwise detent. Returning it to the on position restores the normal display. This behaviour does not establish whether the operating system enters suspend or remains running.

A Logitech K400 wireless keyboard, verified on a separate computer, was tested using its USB receiver in all four external USB-A ports. No visible response was observed during normal operation. Escape, Ctrl+Alt+F2, Space and Ctrl+C were also tried during boot; Ctrl+Alt+F2 was repeated and held. No visible console or alternative boot interface appeared.

USB enumeration, keyboard input events and console availability were not measured. These are negative results for the tested peripheral and key combinations, not proof that USB HID or local consoles are unsupported.

## Removable media

An existing Linux live USB drive containing a bootloader was tested during power-on and by insertion during normal slideshow operation. Its suitability for APQ8016 was not established.

For this table, port positions are defined with the device viewed from the rear, facing the external connectors.

| Port | Power-on with media inserted | Insertion during slideshow |
| --- | --- | --- |
| Upper left | Activity LED blinked | Activity LED blinked |
| Lower left | No visible LED activity | No visible LED activity |
| Upper right | Activity LED blinked | Activity LED blinked |
| Lower right | No visible LED activity | No visible LED activity |

Normal device startup continued in all cases. Activity on the upper ports occurred before the visible splash during cold boot and resembled activity during insertion after startup. No external boot was observed.

An activity LED is not evidence of bootloader access, successful enumeration, or a valid boot image. No electrical measurements were performed. The USB controller's role and the carrier's physical port routing remain unverified. A direct cable between USB host ports is not an appropriate test.

## Reference platform research

The [Variscite Yocto layer](https://github.com/varigit/meta-variscite-dart-sd410) was examined at:

- master: `21ad60f2940b411dee2e8dc5f9be19f9130acfcf`
- jethro-var01: `162c72ba9fca270ddb01dcf66565df88a9f5ad53`

The older reference configuration includes Linux USB storage support. The jethro-var01 layer refers to an ARM64 Linux 4.4 configuration, kernel revision `fe0d8f2c7aa2481c2c3df50b04fbe531feb8b74f`, device tree `qcom/apq8016-var-sd410.dtb`, and Android-style boot image tooling. The documented reference root device is `/dev/mmcblk0p10`. None of these settings has been verified on the KOMP itself.

The [lk2nd](https://github.com/msm8916-mainline/lk2nd) source was examined at revision `b1a546b4eb3d2ad21c7f0121cb88fce62e11e078`. Its documentation describes Android boot images, Fastboot boot and extlinux support. The inspected block-device code included MMC/SD implementations; a USB mass-storage backend was not identified in the examined paths. No KOMP-specific target or established means of launching lk2nd on this unit was identified.

Reference software was inspected only. No alternative boot image was built, installed or tested. Support for removable media within Linux must not be confused with bootloader support.

## Result

No working external boot or local shell method was identified. The installed bootloader, device tree, storage layout and USB topology remain unverified. See [software reference notes](initial-investigation.md) for firmware precautions.
