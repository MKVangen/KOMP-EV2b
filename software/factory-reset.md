# Factory reset

Test date: 16 December 2026. Hardware: EV2b Main rev 03. Device software: 4.3.2.

## Preconditions

The reset was performed through the family app with authorised administrator access and a working internet connection. A reset removes existing user associations, content and settings; ensure that content is no longer required and that the existing administrator authorises the operation.

The vendor's [factory reset instructions](https://help.komp.family/no-no/knowledge/hvordan-kan-jeg-gjenopprette-komp-til-fabrikkinnstillinger) document the online administrator requirement.

## Reason for testing

After several users were removed from the device, their previously shared photographs were no longer visible in the app but continued to appear on the physical display, including after restart. The location and persistence mechanism of those photographs were not determined.

## Procedure

1. With the device online, open the device settings in the family app.
2. Open the About Komp section and select the factory reset option.
3. Allow the device to restart. The registration screen displays a new registration keyword.
4. Configure Wi-Fi through the app, using Bluetooth as required.
5. Register the device again with an authorised account and verify administrative access, subscription status and normal functions.

The English menu descriptions above are translations of the Norwegian app and vendor instructions. Registration keywords and device identifiers must be kept private.

## Photographic record

The following photographs document the observed post-reset registration sequence. Registration credentials and identifying profile details are masked. The photographs are otherwise unaltered apart from JPEG re-encoding and metadata removal.

![Post-reset registration screen; registration keyword redacted; software version 4.3.2 visible.](../images/9600-post-reset-registration.jpg)

*Figure 1. Post-reset registration screen; registration keyword redacted; software version 4.3.2 visible.*

![Wi-Fi configuration screen with Bluetooth and Wi-Fi indicators.](../images/9601-wifi-configuration.jpg)

*Figure 2. Wi-Fi configuration screen with Bluetooth and Wi-Fi indicators.*

![Notification of one newly registered user.](../images/9602-registration-progress.jpg)

*Figure 3. Notification of one newly registered user.*

![New user displayed after registration; profile photograph and name redacted.](../images/9603-registration-complete.jpg)

*Figure 4. New user displayed after registration; profile photograph and name redacted.*

## Observed results

| Item | Before reset | After reset |
| --- | --- | --- |
| Reported device software | 4.3.2 | 4.3.2 |
| App subscription status | Basic | Basic |
| Device registration keyword | Existing | New |
| User associations | Multiple users | One administrator |
| Previously shared photographs | Present | No longer visible |
| App content feed | Existing content | Empty before new sharing |
| Wi-Fi | Operational | Operational after configuration |
| New photo sharing | Operational | Operational |
| Video calls | Operational | Operational |

The existing account was used for re-enrolment. The newly registered administrator was the only associated user. No paid subscription purchase was reported during the test.

The unchanged reported version is consistent with a reset of user data and configuration rather than a downgrade. It does not prove that no system files were changed. No storage inspection was performed, and disappearance of old photographs from the display and app does not establish secure physical erasure.

## Limitations

This procedure demonstrates authorised reset and re-enrolment on one unit, not a local recovery or ownership-transfer mechanism. The Basic result must not be generalised to other devices or accounts. See [ownership and reuse](ownership-and-reuse.md) and [network behaviour](network-behaviour.md).
