Apple's [ShareKit payload](https://developer.apple.com/documentation/devicemanagement/sharekit) was officially deprecated after macOS 10.12. You can find the Share menu in apps like Safari and Finder, and if you click 'More' this will take you into the 'Extensions' System Preferences pane where these options can enabled or disabled by the user. Some cannot be disabled.

Despite the ShareKit payload being deprecated, the payload still works as expected for removing options from the Share menu, both at user-level and system-level.

The easiest way to disable all Share menu options is to add the `SHKAllowedShareServices` key but include no values.