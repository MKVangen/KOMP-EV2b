# Ownership and reuse

Observations and vendor documentation reviewed on 16 December 2026.

## Administrative access

Physical possession of a device does not by itself establish administrative access in the family app. The inspected unit remained associated with existing accounts until an existing administrator granted the necessary access and an authorised reset was performed.

| Scenario | Evidence |
| --- | --- |
| Existing administrator performs reset | Vendor-documented method; verified on the inspected unit |
| Existing administrator grants access to an ordinary associated user | Verified |
| Re-enrolment with the same account after reset | Verified |
| Transfer to an entirely new account | Not tested |
| Device with unknown or unavailable previous administrator | Not tested |
| Local reset without app or network access | No method identified |

The vendor's [used-device guidance](https://help.komp.family/no-no/selge-eller-kj%C3%B8pe-en-brukt-komp) advises sellers to reset the device and confirm that a new registration keyword appears. For a device that has not been reset, it instructs the buyer to obtain administrator access from the previous owner. The [factory reset guidance](https://help.komp.family/no-no/knowledge/hvordan-kan-jeg-gjenopprette-komp-til-fabrikkinnstillinger) also describes a customer-support reset route requiring the device to be online. That route was not tested.

A second-hand or recovered device may therefore be electrically functional yet require assistance with its existing registration before normal use. This is an administrative prerequisite, not proof of a hardware-level lock or a specific boot security mechanism.

## Subscription status

The vendor's [subscription guidance](https://help.komp.family/no-no/knowledge/komp-family-abonnement) distinguishes purchases before and after 28 November 2022. It describes subscription service as optional for purchases before that date and required for later purchases. The carrier board manufacturing date alone does not establish a device's purchase date or eligibility.

On the inspected EV2b, the app reported Basic before and after factory reset, with working photo sharing and video calls over Wi-Fi. Re-enrolment used the same account. The exact original purchase date was not verified. Continuation of Basic on a different account, on another unit or under future service terms has not been established.

## Reuse limitations

Authorised reuse with original software was verified. Standalone operation independent of the vendor service, an alternative operating system, and local shell access were not demonstrated. No procedure for bypassing account association is documented here.

See [factory reset](factory-reset.md) for the tested procedure and [USB and boot](usb-and-boot.md) for the external-interface investigation.
