# Bluetooth Low Energy and GATT investigation

## Scope

External BLE testing was performed on 16 December 2026 on the inspected KOMP EV2b (EV2b Main rev 03, Variscite DART-SD410 rev 1.01), following the authorised factory reset and re-enrolment described in [factory-reset.md](factory-reset.md). The device was operating normally, displaying photographs, rather than being deliberately placed into Wi-Fi configuration mode.

The objective was to document the exposed interface and identify software and model information. The results below describe one device and firmware version, not all KOMP products.

## Test environment and discovery

- Client: Bazzite Linux, BlueZ, `bluetoothctl` and `busctl` using the system D-Bus.
- The local Bluetooth controller reported HCI version 0x0c (Bluetooth 5.3). This is a property of the client controller, not a confirmed Bluetooth version for KOMP.
- LE scanning discovered a device named `ev2`, with a public Bluetooth address and advertising flags 0x06 (LE General Discoverable Mode; BR/EDR Not Supported).
- Advertised service UUID: `500ab5ec-833d-4c10-92ca-12df7033d9b6`.
- BlueZ reported Paired, Bonded and Trusted as false in the initial device-information observation. No explicit pairing or trust operation was requested during the tests.
- The observed Bluetooth address and other unit-specific identifiers are omitted.

An initial connection was reported successful, but the subsequent device information showed it had disconnected. The initial GATT enumeration command was invalid in its command context; it did not constitute a valid negative GATT test. Subsequent tests used the BlueZ D-Bus API, which allowed discovery to complete.

## Observed GATT inventory

Seven services, 22 characteristics and 16 descriptors were observed after BlueZ reported `ServicesResolved=true`.

The service and characteristic labels below are the BlueZ object-path suffixes observed on this device. These are useful for reproducing this particular capture, but should not be treated as stable identifiers across firmware versions or devices. Use UUIDs to identify attributes.

For standard Bluetooth UUIDs, the four-digit representation expands to `0000xxxx-0000-1000-8000-00805f9b34fb`. Custom UUIDs are given in full. Flags are those reported by BlueZ; their presence is not proof that every advertised operation will succeed. A dash means no descriptor was listed in the observed inventory.

### Standard services

| Service / UUID | Characteristic | UUID | Flags | Descriptors (object: UUID) |
| --- | --- | --- | --- | --- |
| service0001 / 1800 (Generic Access) | char0002 | 2A00 | read | — |
| | char0004 | 2A01 | read | — |
| | char0006 | 2AA6 | read | — |
| service0008 / 1801 (Generic Attribute) | char0009 | 2A05 | indicate | desc000b: 2902 |
| | char000c | 2B29 | read, write | — |
| | char000e | 2B3A | read | — |
| service0012 / 180A (Device Information) | char0013 | 2A50 | read | — |

### service0015 — `4276cacd-adec-46c2-9a35-77fc4c5b21b6`

| Characteristic | UUID | Flags | Descriptors | Observed description |
| --- | --- | --- | --- | --- |
| char0016 | 71e335ab-51e0-4c62-a519-2a9772fcb149 | read, write | — | — |
| char0018 | 660e1793-6523-4dbb-b4b3-eff504144c4a | write | — | — |

### service001a — `cf77a3df-5b29-4f20-95b8-7c090e843e40`

| Characteristic | UUID | Flags | Descriptors | Observed description |
| --- | --- | --- | --- | --- |
| char001b | 01163252-068b-4aba-ba1e-7ddc38a70484 | write, notify | desc001d: 2902 | — |
| char001e | 40a4bb5c-1e3f-4db3-8f91-907a80879609 | write | desc0020: 2901 | `remove_network` |
| char0021 | 88bd435c-936a-4708-aea6-7df474fb611c | read, write, notify | desc0023: 2902 | — |
| char0024 | 38f8e7ee-befe-4aa4-b9f5-20181fc0f80f | read, write, notify | desc0026: 2902 | — |
| char0027 | bc7f6934-5de4-4cb5-b98e-43479e944e66 | write, notify | desc0029: 2902; desc002a: 2901 | `debug_network` |
| char002b | 84050acb-12a2-4217-9cae-912f495abddb | read, write, notify | desc002d: 2902 | — |

### service002e — `8f4291a1-780c-40db-b913-87bef4a4dde4`

| Characteristic | UUID | Flags | Descriptors | Observed description |
| --- | --- | --- | --- | --- |
| char002f | a3a462f9-0308-46ff-adb1-91cc25fbb60f | notify | desc0031: 2902; desc0032: 2901 | `session` |

### service0033 — `500ab5ec-833d-4c10-92ca-12df7033d9b6`

This is the service UUID observed in advertisements.

| Characteristic | UUID | Flags | Descriptors | Observed description |
| --- | --- | --- | --- | --- |
| char0034 | d97ee22f-e36d-4095-8566-01a6f36e86ca | read | desc0036: 2901 | `inventory_id` |
| char0037 | 1187761b-469f-4df5-a464-e8058729fb6c | read | desc0039: 2901 | `patch_id` |
| char003a | 981a7b29-1231-44d6-9361-d91a4047d199 | read | desc003c: 2901 | `base_id` |
| char003d | 32fe8161-d133-4350-89e5-4f8761d9ad6b | read | desc003f: 2901 | `semver_version` |
| char0040 | 647e294e-5b9b-4133-90ec-d25685b6749b | read | desc0042: 2901 | `model` |
| char0043 | 2ca5c248-8681-4a39-9211-2a3110f460be | read | desc0045: 2901 | `serial_number` |

### Descriptor summary

All 16 observed descriptors were standard UUIDs: nine Characteristic User Description descriptors (2901) and seven Client Characteristic Configuration descriptors (2902). All nine 2901 values were successfully read and decoded as text. No 2902 values were deliberately written, and no explicit notification subscriptions were started.

The descriptions are literal strings returned by the device. They do not establish the implementation, message format, authentication requirements or effects of the associated characteristics. In particular, `debug_network` is not evidence of a shell or privileged debugging interface.

## Read-only software identification

Four selected characteristics in service0033 were read successfully using `org.bluez.GattCharacteristic1.ReadValue` with an empty options dictionary.

| Description | Returned bytes | Observed value |
| --- | ---: | --- |
| patch_id | 0 | Empty byte array (successful read) |
| base_id | 64 | Lowercase ASCII hexadecimal string; exact value withheld |
| semver_version | 5 | `4.3.2` |
| model | 3 | `ev2` |

The version matches the version previously reported in the official app. The model string is a software-reported identifier and does not replace the physical EV2b board identification.

The format of base_id is consistent with a 256-bit hexadecimal identifier, but the underlying algorithm, referenced object and whether the value is shared between units are unknown. An empty patch_id is not proof that the device has never been updated. The exact base_id value is withheld until its scope is better understood. The inventory_id and serial_number characteristic values were deliberately not read.

## Reproduction method

Use a device you own or are authorised to examine. The following is an anonymised reconstruction of the successful method, not an exact transcript or a separately executed script. The local controller and object-path suffixes may differ. No mobile app is required for these particular BLE reads.

1. Run a bounded LE scan with `bluetoothctl --timeout 35 scan le` and identify the target device locally. Keep discovery active while locating its BlueZ object, for example from another terminal.
2. Set `DEV` to the target Device1 path under `/org/bluez/hci0/`, using the observed local address with underscores in place of colons. If using a different adapter, adjust the path.
3. Read the RSSI property, connect using Device1.Connect, and poll ServicesResolved until true. Use a bounded timeout; retry later if discovery or connection fails.
4. Enumerate the device's descendants using the filtered object tree. Read UUID and Flags properties on the appropriate interfaces.
5. Identify 2901 descriptors from their UUID, and use ReadValue to retrieve their descriptions. Read only selected, identified characteristics when documenting software information.
6. Disconnect after the test.

Example D-Bus commands (variables must refer to the locally discovered objects):

```sh
busctl --system --timeout=2s get-property org.bluez "$DEV" org.bluez.Device1 RSSI
busctl --system --timeout=15s call org.bluez "$DEV" org.bluez.Device1 Connect
busctl --system --timeout=2s get-property org.bluez "$DEV" org.bluez.Device1 ServicesResolved
busctl --system --timeout=3s --list tree org.bluez | grep -F "$DEV/"
```

For a service, characteristic or descriptor identified from that tree:

```sh
busctl --system --timeout=2s get-property org.bluez "$SERVICE" org.bluez.GattService1 UUID
busctl --system --timeout=2s get-property org.bluez "$CHAR" org.bluez.GattCharacteristic1 UUID
busctl --system --timeout=2s get-property org.bluez "$CHAR" org.bluez.GattCharacteristic1 Flags
busctl --system --timeout=2s get-property org.bluez "$DESC" org.bluez.GattDescriptor1 UUID
```

For a confirmed 2901 descriptor, or a selected read-only software-information characteristic:

```sh
busctl --system --timeout=3s call org.bluez "$DESC" org.bluez.GattDescriptor1 ReadValue 'a{sv}' 0
busctl --system --timeout=3s call org.bluez "$CHAR" org.bluez.GattCharacteristic1 ReadValue 'a{sv}' 0
busctl --system --timeout=2s call org.bluez "$DEV" org.bluez.Device1 Disconnect
```

The ReadValue calls return byte arrays. The observed descriptions and four selected software/model values were interpreted as UTF-8 text. Keep raw unit-specific identifiers private. The successful test blocks used finite discovery and connection windows, an overall shell timeout, and an exit cleanup handler.

## Connection reliability

| Test | RSSI before connection | RSSI after connection | Outcome |
| --- | ---: | ---: | --- |
| Initial connection | — | −94 dBm (subsequent device info) | Connection reported; disconnected by later observation; enumeration command invalid |
| After relocation and cold start | −89 dBm | — | Service discovery completed |
| Attribute inventory | — | — | Full inventory obtained |
| Description read, two attempts | — | — | Connection timed out twice (8 s D-Bus timeout) |
| Description read, revised test | −88 dBm | −77 dBm | All nine descriptions read |
| Software read, first attempt | — | — | Target not discovered within polling window |
| Software read, second attempt | −87 dBm | −76 dBm | Four selected values read |

KOMP was moved closer to the client and power-cycled between the first and subsequent successful discovery attempts. The later connection timeout was increased to 15 seconds. Because several conditions changed, the cause of the improvement was not isolated. The BlueZ Device1 RSSI property is an observed discovery signal value; the samples do not establish a continuous connected-link RSSI measurement or a precise advertising interval.

## Limitations and status

- No explicit pairing, trust, GATT characteristic or descriptor writes, or notification subscription operations were requested during these tests. This does not establish the absence of link security or application-level authentication.
- No unknown command payloads were sent. The meanings and behaviour of custom write and notify characteristics remain unverified.
- No local shell, firmware image, filesystem access or alternative boot mechanism was obtained.
- This is a record of the exposed attribute inventory and selected successful read operations, not a complete protocol specification.

## References

- [BlueZ Device API](https://bluez.readthedocs.io/en/latest/device-api/)
- [BlueZ GATT API](https://bluez.readthedocs.io/en/latest/gatt-api/)
- [Bluetooth SIG Assigned Numbers](https://www.bluetooth.com/specifications/assigned-numbers/)

References describe the general Bluetooth and BlueZ interfaces. KOMP-specific UUIDs, descriptions and results above come from the local observations, not from vendor protocol documentation.
