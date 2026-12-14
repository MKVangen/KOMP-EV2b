# KOMP EV2b — Hardware Documentation

Independent technical documentation of the No Isolation KOMP EV2b, based on physical inspection of a unit fitted with the EV2b Main rev 03 carrier board.

![Front view of the KOMP EV2b](images/9416-front.jpg)

![Internal construction of the KOMP EV2b](images/9458-internal-overview.jpg)

## Overview

| Item | Specification |
| --- | --- |
| Carrier board | EV2b Main rev 03, dated 13 October 2020 |
| System-on-module | Variscite DART-SD410 rev 1.01 |
| Processor family | Qualcomm APQ8016 / Snapdragon 410 |
| Display | AU Optronics P215HVN01.2, 21.5-inch Full HD |
| Cellular modem | Quectel EC25-EUX Mini PCIe |
| Wireless module | H&D Wireless SPB228-D |
| External power supply | 12 V DC, 5 A, centre-positive |
| Enclosure width × height | 510 × 364 mm |
| Mounting hole spacing | 75 × 75 mm |
| Unit weight | 3,225 g |

Processor and display specifications are based on identified component families; dimensions and weight were measured on the inspected unit.

## Documentation

- [Mechanical construction and teardown observations](hardware/mechanics.md) — dimensions, enclosure, fasteners and disassembly details.
- [Component inventory](hardware/components.md) — assemblies, integrated circuits, interfaces and manufacturer references.
- [Test point markings](hardware/test-points.md) — carrier and camera board labels.
- [Software reference notes](software/initial-investigation.md) — relevant development resources and unverified system characteristics.
- [Photographic documentation](images/README.md) — captioned photographic reference with identifying information redacted.

## Scope and limitations

Physical inspection took place on 13 December 2026. Findings apply to the inspected hardware revision. Observed markings, measured dimensions, manufacturer specifications and inferred circuit functions are distinguished throughout the documentation.

Installed RAM and storage capacities, original software configuration, electrical characteristics of the debug interface and operating system compatibility remain unverified. No electrical testing or firmware modification was performed during the documented inspection.

Disconnect power before disassembly. Test point labels alone do not establish safe electrical connection parameters.

## Documentation methodology and AI assistance

Physical disassembly, inspection, photography and measurements were performed by the repository owner (MKVangen). OpenAI's ChatGPT assisted with photographic interpretation, component identification, technical research, translation, drafting and editing of the English documentation, preparation of redacted photographs, and organisation of the repository.

AI-assisted interpretations may contain errors and are not a substitute for physical measurements or manufacturer documentation. Confirmed observations, reference specifications and unverified interpretations are distinguished wherever possible. Corrections supported by evidence are welcome.

## License and attribution

Original documentation and photographs are licensed under [CC BY-SA 4.0](LICENSE.md), to the extent the contributor holds the relevant rights. Third-party rights are excluded. Product and component names are used for identification.

This documentation is independent and is not affiliated with or endorsed by No Isolation, Abilia or any component manufacturer.
