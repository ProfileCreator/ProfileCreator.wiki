Per [ProfileManifests Issue 292](https://github.com/ProfileCreator/ProfileManifests/issues/292), it was identified that the domain for the SmartCard payload was incorrect. As a result, profiles with the payload added were not respected. This has subsequently been addressed in [PR 293](https://github.com/ProfileCreator/ProfileManifests/pull/293).

Because the 0.3.2 beta version of ProfileCreator has the now old, incorrect domain you will now see *2* x SmartCard payloads. Unfortunately, until a new app version is built this cannot be resolved.

To determine the correct payload to use - `com.apple.security.SmartCard` -, select the payload from the list and click 'SmartCard' at the very top of the Payload Builder to reveal the payload domain.

The correct payload domain should be listed on top.

![SmartCard Duplicates](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Payloads_SmartCardDuplicates.png)