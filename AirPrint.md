Per [issue #173](https://github.com/ProfileCreator/ProfileCreator/issues/173), there is a known bug where a despite entering an `integer` to define a specific AirPrint `Port` for iOS, any entered number within the valid range is incorrectly turned into a `string`. As a result, this produces an error when attempting to create a profile.

**Before**

![Before GUI](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/AirPrint_Error_Before_GUI.png)
![Before XML](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/AirPrint_Error_Before_XML.png)

**After**

![After GUI](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/AirPrint_Error_After_GUI.png)
![After XML](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/AirPrint_Error_After_XML.png)

To work around this issue, you can either:

- Create this Profile / Payload with [iMazing Profile Editor](https://imazing.com/profile-editor)
- Use the workaround listed below

## Workaround

1. Add the AirPrint payload in ProfileCreator.
2. Add the AirPrint preference and create as many entries as desired. Edit all preferences **except** `Port`. Leave the default value of `0`.
3. [Export the profile](https://github.com/ProfileCreator/ProfileCreator/wiki/Export-a-Profile) without signing it.
4. Open the .mobileconfig file in your text editor of choice and configure the `Port` preference values to the desired port number(s) within the range (0 - 65535).
5. Save the .mobileconfig file and deploy it. If you wish to sign the profile, [click here for options](https://github.com/ProfileCreator/ProfileCreator/wiki/Profile-Signing-with-Certs-on-10.15-Catalina).