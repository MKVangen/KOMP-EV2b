# Component inventory

Inspection: 13 December 2026. This inventory describes one physical EV2b unit, not every KOMP revision. Component markings were recorded during inspection. Vendor specifications are reference information, not measurements of this device. Inferred functions and uncertain identifications are labelled separately.

## Main assemblies

| Assembly | Identification | Evidence / limitations |
| --- | --- | --- |
| Carrier board | No Isolation AS EV2b Main rev 03, 13/10/2020 | PCB marking; 12 V / 4 A |
| System-on-module | Variscite DART-SD410 rev 1.01, VSMSD410-207B, VPC0273 | Module marking; two 90-pin connectors J1/J2; four mounting holes, two used |
| Processor | Qualcomm APQ8016 / Snapdragon 410, quad Cortex-A53 up to 1.2 GHz, Adreno 306 | Module family specification, not runtime verified |
| RAM / storage | LPDDR3 / eMMC | Variscite documents module configurations including 1 GB RAM / 8 GB eMMC and 2 GB RAM / 16 GB eMMC. Installed capacities are unknown; the module marking has not been mapped to an ordering option |
| Power management | Qualcomm PM8916 (001) | SoM underside marking |
| LCD | AU Optronics P215HVN01.2 | Panel label; 21.5-inch Full HD class |
| Camera | No Isolation AS EV2b Camera rev 03, 13/10/2020 | PCB marking; sensor and interface unverified |
| Cellular modem | Quectel EC25-EUX, EC25EUXGA-MINIPCIE | Module label; MAIN and DIV connected, GNSS unconnected |
| Wi-Fi / Bluetooth | H&D Wireless SPB228-D (U20) | Module marking; two antenna connections |
| Wi-Fi antennas | 2 × Molex 146153 | Labels; 2.4/5 GHz |
| Cellular antennas | Molex 212570 and 146185 | Labels; exact MAIN/DIV routing not established |
| Speaker | Visaton SC 5.9 OM, article 8002, 4 Ω | Speaker label |
| Rotary control | Taiwan Alpha, five wires | Marking appears B10K; potentiometer and switch interpretation unverified |
| External power supply | 100–240 V AC, 50/60 Hz, 1.4 A max input; 12 V DC, 5 A, centre-positive output | Adapter label; 60 W rating is not actual consumption |

## Carrier ICs

| Ref. | Identification | Function / confidence |
| --- | --- | --- |
| U16 | TI SN65DSI84-Q1 (DSI84TQ1) | MIPI DSI to dual-link LVDS bridge; identification from marking |
| U4 | SMSC / Microchip USB2514B | USB 2.0 hub; exact board USB topology unknown |
| U23 | Microchip MCP3002 (marking interpreted as 3002I) | Candidate 10-bit dual-channel SPI ADC |
| U21 | TI TXS0104E (YF04E) | Four-channel level translator; signal routing unverified |
| U27 | TI TXS0104E (YF04E) | Underside level translator; signals unknown |
| U14 | SOT-223, SH marking | Unidentified; possible TLV1117LV18, not confirmed |
| U17 / U6 | Six-pin ICs, marking uncertain | Function unknown; do not infer UART voltage |

## Interfaces and working hypotheses

- Display: SoM MIPI DSI → U16 → LVDS cable marked 520167.0113 → LCD is the likely path. J8 is visible. Cable shielding uses copper foil. Actual wiring, timing, backlight supply and register configuration remain unverified.
- The AUO P215HVN01.2 final specification (rev 1.0, 31 January 2021, sections 2 and 3.3) specifies 1920 × 1080, dual-channel 8-bit LVDS, a 30-pin signal connector and nominal 5 V LCD supply (4.5–5.5 V operating range). This supply specification excludes the LED backlight. The KOMP cable pinout and backlight circuit have not been measured. Verify the original datasheet and actual wiring before connecting external equipment.
- Cellular modem uses a Mini PCIe form factor; the module family carries USB 2.0 data. This does not establish a PCIe data connection on the carrier.
- Rotary control → MCP3002 ADC → TXS0104E level translation → SoM SPI is a hypothesis, not a traced circuit. The switch circuit has not been mapped.
- Camera flex cable and labelled supply pads are consistent with a possible MIPI CSI-2 interface, but the interface has not been verified.
- Speaker connector J7 is a candidate only. Symmetric filter networks near L17/L18 may relate to audio, but this is unverified.
- SoM underside T192 / PD4P may be a 19.2 MHz timing component. The purpose of the two large gold areas is unknown.

## References

Manufacturer product pages for the SoM, display bridge, USB hub, ADC, level translator and speaker were cross-checked on 13 December 2026. These establish component-family specifications, not the wiring or function of the assembled KOMP. The exact installed module configuration and KOMP-specific display wiring remain unverified. The AUO final specification is available through a third-party host; its extracted text was inspected, but page images could not be retrieved.

- [Variscite DART-SD410](https://variscite.com/system-on-module-som/qualcomm-snapdragon-410/dart-sd410/)
- [Variscite DART-SD410 datasheet](https://variscite.com/wp-content/uploads/2017/12/DART-SD410-Datasheet.pdf)
- [TI SN65DSI84-Q1](https://www.ti.com/product/SN65DSI84-Q1)
- [Microchip USB2514B](https://www.microchip.com/en-us/product/usb2514b)
- [Microchip MCP3002](https://www.microchip.com/en-us/product/MCP3002)
- [TI TXS0104E](https://www.ti.com/product/TXS0104E)
- [Quectel EC25 Mini PCIe series](https://www.quectel.com/product/lte-ec25-mini-pcie-series/)
- [Visaton SC 5.9 OM, 4 ohm](https://www.visaton.de/en/products/drivers/fullrange-systems/sc-59-om-4-ohm)
- [AUO P215HVN01.2 final specification, rev 1.0 (third-party host)](https://miqidisplay.com/wp-content/uploads/2025/04/P215HVN01.2.pdf)
- [Komp technical specifications — EV2b](https://help.komp.family/knowledge/technical-specifications)
- [Variscite evaluation kit configurations](https://variscite.com/system-on-module-som/qualcomm-snapdragon-410/dart-sd410-evaluation-kits/)

## Photographic evidence

- [Carrier top](../images/9432-carrier-top.jpg), [SoM underside](../images/9466-som-underside.jpg), [PMIC](../images/9464-pmic.jpg)
- [LCD model label](../images/9422-lcd-label.jpg), [display bridge](../images/9442-display-bridge.jpg), [LCD cable](../images/9430-lcd-cable.jpg)
- [USB hub](../images/9443-usb-hub.jpg), [ADC and translator area](../images/9444-adc-level-translator.jpg), [underside translator](../images/9451-underside-level-translator.jpg)
- [Camera board](../images/9424-camera-board.jpg), [cellular antennas](../images/9425-cellular-antennas.jpg), [speaker](../images/9427-speaker.jpg), [rotary control](../images/9429-rotary-control.jpg)
- [Pair of Molex 146153 Wi-Fi antennas and nearby rotary control](../images/9426-wifi-antennas.jpg)
- [H&D Wireless SPB228-D module and antenna connectors](../images/9434-wireless-module.jpg)
- [Carrier DC input, 12 V / 4 A marking and nearby components](../images/9435-carrier-power-input.jpg)
- [EV2b Main rev 03 marking and PCB date 13/10/2020](../images/9436-carrier-revision.jpg)
- [Carrier area exposed with the cellular modem removed](../images/9440-carrier-modem-removed.jpg)
- [DART-SD410 rev 1.01 top side, heatsink and module marking](../images/9441-som-top.jpg)
