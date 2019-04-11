* [Payload Library](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Payloads#payload-library)
  * [Show Custom](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Payloads#show-custom)
  * [Show Apple Domains](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Payloads#show-apple-domains)
  * [Show Apple Managed Preferences](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Payloads#show-apple-managed-preferences)
  * [Show Application Managed Preferences](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Payloads#show-application-managed-preferences)
  * [Show Application Managed Preferences Local](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Payloads#show-application-managed-preferences-local)
* [Payload Library Display Settings](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Payloads#payload-library-display-settings)
  * [Show Domain as Title](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Payloads#show-domain-as-title)
  * [Show Local Preferences For Applications Only](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Payloads#show-local-preferences-for-applications-only)
* [Payload Manifests]()
  * [Automatically check for updates (on launch)](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Payloads#automatically-check-for-updates-on-launch)
  * [Automatically download available updates](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Payloads#automatically-download-available-updates)

![Payloads](https://github.com/erikberglund/ProfileCreator/blob/master/resources/wiki/Preferences_Payloads.png)

# Payload Library

### Show Custom

![Custom](https://github.com/erikberglund/ProfileCreator/blob/master/resources/wiki/Payloads_Bar_Custom.png)

Default Setting: Enabled

Show/hide the custom payload list.

### Show Apple Domains

![Apple Domains](https://github.com/erikberglund/ProfileCreator/blob/master/resources/wiki/Payloads_Bar_AppleDomains.png)

Default Setting: Enabled

Show/hide the Apple Domains payload list.

### Show Apple Managed Preferences

![Apple Managed Preferences](https://github.com/erikberglund/ProfileCreator/blob/master/resources/wiki/Payloads_Bar_AppleManagedPreferences.png)

Default Setting: Enabled

Show/hide the Apple Managed Preferences payload list.

### Show Application Managed Preferences

![Application Managed Preferences](https://github.com/erikberglund/ProfileCreator/blob/master/resources/wiki/Payloads_Bar_ApplicationManagedPreferences.png)

Default Setting: Enabled

Show/hide the Application Managed Preferences payload list.

### Show Application Managed Preferences Local

![Application Managed Preferences Local](https://github.com/erikberglund/ProfileCreator/blob/master/resources/wiki/Payloads_Bar_ApplicationManagedPreferencesLocal.png)

Default Setting: Disabled

Show/hide the Application Managed Preferences Local payload list.  This feature is still in development.  The idea is to achieve functionality similar to [mcxToProfile](https://github.com/timsutton/mcxToProfile) to read local .plist files, take the preferences and incorporate them into a profile.

# Payload Library Display Settings

### Show Domain as Title

Default Setting: Disabled

By default, payloads from the sidebar display the user-friendly name (`pfm_title`).  If you wish to instead show the payload domain name (`pfm_name`), enable this preference.

### Show Local Preferences For Applications Only

Default Setting: Enabled

If you choose to enable [Show Application Managed Preferences Local](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Payloads#show-application-managed-preferences-local), leaving this preference enabled will only display payloads for locally-installed applications.  Alternatively, if you disable this preference all detected payloads will be displayed.

# Payload Manifests

### Automatically check for updates (on launch)

Default Setting: Enabled

By default, when ProfileCreator is launched it will automatically check with the [ProfileManifests](https://github.com/erikberglund/ProfileManifests) repo for updates.

### Automatically download available updates

Default Setting: Enabled

By default, if ProfileCreator detects updates are available from the [ProfileManifests](https://github.com/erikberglund/ProfileManifests) repo it will automatically download them.