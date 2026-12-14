# Mechanical construction and teardown observations

Inspection: 13 December 2026. One KOMP EV2b unit, carrier revision 03. Dimensions and weights were measured with a tape measure and scale; they are not manufacturer-specified tolerances.

| Item | Measurement |
| --- | --- |
| Enclosure width × height | 510 × 364 mm |
| Enclosure depth, excluding stand | 22–55 mm |
| Integrated stand | Approximately 90 mm (overall depth including stand not established) |
| Rotary knob diameter | Approximately 35 mm |
| Visible display area | 475 × 266 mm |
| Calculated visible diagonal | 544.4 mm / 21.43 in |
| Mounting hole spacing | 75 × 75 mm; approximately 105 mm diagonal |
| Unit weight | 3,225 g |
| External power adapter weight | 287 g |
| Combined measured-item weight | 3,512 g |

Mounting spacing is consistent with VESA 75 × 75; thread size has not been checked. Whether a separate mains cable was included in the adapter weight is not established.

Viewed from the rear, the central features from top to bottom are the integrated carrying handle, VESA mount, product label, DC power input and integrated stand. USB-A connector blocks and the SIM slot are on the left, below the level of the VESA mount. Two stacked USB-A connector blocks are visible, each appearing to contain two receptacles. Four physical receptacles are inferred; their individual functionality and internal topology have not been tested. The manufacturer's EV2b specifications identify USB 2.0 without stating a port count. No external HDMI or RJ45 connector was observed. See the [manufacturer's EV2b specifications](https://help.komp.family/knowledge/technical-specifications) for published product dimensions and power-connector details; those figures are distinct from the measurements above.

## Fasteners

| Assembly | Count | Tool |
| --- | ---: | --- |
| Rear cover | 10 | Torx T8 |
| Carrier board | 5 | Torx T8 |
| Camera board | 2 | Torx T8 |
| Speaker | 4 | Torx T8 |
| Cellular modem | 2 | Torx T6 |
| System-on-module | 2 | 2.0 mm slotted bit |

Total: 25 identified screws (21 T8, 2 T6, 2 slotted), excluding VESA fasteners and any unexamined hardware. Camera and speaker fasteners were identified; removal of those assemblies was not confirmed.

## Observations during disassembly

- Disconnect the external power supply before opening. This is a teardown record, not a complete repair procedure.
- Rear cover screws: four along the top, four along the bottom, one on each lower side. Two tight clips are located near the single side screws; once one releases, the cover can pivot away. Do not force cables or clips.
- The carrier board has four corner screws and a fifth between the USB ports. A separate PC/ABS-marked plastic frame provides mounting and cable retention.
- The cellular modem is removable; its antenna leads remained attached during inspection.
- The DART-SD410 module is held by two slotted screws and two board-to-board connectors. Both heatsinks remained attached.
- The camera flex cable connects to the underside of the carrier. Preserve the original cable routing and shielding.
- Original copper tape loses adhesion after peeling. Minimise removal and preserve the original shielding and any grounding paths. If replacement is needed, match its electrical properties. Loose conductive foil must not contact circuitry.

The carrier was reinstalled during inspection. Final enclosure closure and post-reassembly electrical function are not documented. No permanent modifications were reported.

## Additional photographic evidence

- [Rear product label and DC input; individual unit code and QR code masked](../images/9413-product-label.jpg)
- [Two stacked USB-A connector blocks and SIM slot](../images/9414-external-ports.jpg)
