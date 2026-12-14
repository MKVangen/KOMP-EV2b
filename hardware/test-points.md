# Test point markings

Carrier: EV2b Main rev 03. Recorded visually on 13 December 2026. **These are silkscreen labels, not electrical measurements or a verified pinout.** Do not apply voltage, short pads or attach a serial adapter based on these labels alone.

| Pad | Marking |
| --- | --- |
| TP1 | VCC_1V8_LVDS |
| TP3 | USIM_PWR |
| TP4 | UART_TX |
| TP5 | UART_RX |
| TP8 | VCC_12V |
| TP9 | VCC_5V |
| TP10 | VCC_3V7 |
| TP11 | VCC_3V3 |
| TP12 | VCC_1V8 |
| TP13 | IN_GND |
| TP16 | VREG_L12_SDC |
| TP17 | VREG_L11_SDC |
| TP18 | APQ_RESIN_N |
| TP19 | PM_RESIN_IN |
| TP27 | LOCAL_PWR |
| TP29 | GND |
| TP31 | GND |

Additional IN_12V and ground pads were visible.

## UART

TP4 and TP5 are near the USB solder connections on the underside. The traces appear to lead toward U17, whose function is not established. TP29 is marked GND. The SoM family uses 1.8 V GPIO, but carrier UART signal levels cannot be inferred from that specification. Baud rate, console activity, direction relative to the SoM, and access permissions remain untested.

Before any connection, identify ground and measure signal levels with appropriate equipment. Insulate a loose board from the conductive LCD backplate. Begin with passive receive-only observation using compatible equipment if the levels are confirmed.

## Separate camera board

| Pad | Marking |
| --- | --- |
| TP1 | VCC_5V |
| TP2 | VCC_1V5 |
| TP4 | VCC_2V8 |
| TP5 | GND |

TP3 function unknown. Camera pad numbers are independent of carrier pad numbers. No electrical measurements have been performed.

## Additional photographic evidence

- [Carrier underside: TP8, TP11 and TP18 markings](../images/9452-power-reset-test-points.jpg)
- [Carrier underside: TP1 VCC_1V8_LVDS and TP31 GND](../images/9453-lvds-ground-test-points.jpg)
- [UART TX/RX pads and nearby U17 and U6 markings](../images/9455-uart-ic-closeup.jpg)
- [TP27 LOCAL_PWR and adjacent components](../images/9456-local-power-test-point.jpg)

These photographs document visible labels and component placement only; they do not establish electrical characteristics.
