## Index

- [About Sharing](#about-sharing)
- [Disable Share Options](#disable-share-options)
- [Testing the Payload](#testing-the-payload)

### About Sharing

Apple's [ShareKit payload](https://developer.apple.com/documentation/devicemanagement/sharekit) was officially deprecated after macOS 10.12. You can find the Share menu in apps like Safari and Finder, and if you click 'More' this will take you into the 'Extensions' System Preferences pane where these options can be enabled or disabled by the user. Several cannot be disabled.

**Share Menu**

![Share Menu](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/ShareKit_Button_EnabledOptions.png)

**Extensions Share Options**

![Extensions Share Options](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/ShareKit_SystemPrefs_Enabled.png)

### Disable Share Options

Despite the ShareKit payload being deprecated, the payload still works as expected for removing options from the Share menu, both at user-level and system-level.

If your MDM is Jamf, you may or may not have been aware that the Share options are actually bugged and if you attempt to disable any or all of the available options that after saving your changes are not respected. ProfileCreator to the rescue!

The easiest way to disable all Share menu options is to add the `SHKAllowedShareServices` key but include no values (see below).

![ProfileCreator ShareKit GUI](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/ShareKit_Example_GUI.png)

![ProfileCreator ShareKit XML](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/ShareKit_Example_XML.png)

Installing the profile causes no options to appear within the Share menu.

![Share Menu Disabled](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/ShareKit_Button_DisabledOptions.png)

Additionally, if a user goes to the 'Extensions' System Preferences and attempt to manually enable or disable any option the entire list will disappear.

![Extensions Share Options Disabled](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/ShareKit_SystemPrefs_Disabled.png)

### Testing the Payload

Note that if you test installing and removing a profile with the ShareKit payload that you do not need to restart the system or kill any processes. As soon as the profile is installed, your changes should be reflected. When the profile is removed, the previous state will be restored.