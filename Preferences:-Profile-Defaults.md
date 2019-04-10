* [Default Profile Settings](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Profile-Defaults#default-profile-settings)
  * [Organization Name](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Profile-Defaults#organization-name)
  * [Organization Identifier](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Profile-Defaults#organization-identifier)
  * [Disable Optional Keys](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Profile-Defaults#disable-optional-keys)
  * [Distribution](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Profile-Defaults#distribution)
  * [Sign Profile](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Profile-Defaults#sign-profile)
    * [Include Certificates from System Keychain](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Profile-Defaults#include-certificates-from-system-keychain)
    * [Show Untrusted Certificates](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Profile-Defaults#show-untrusted-certificates)
    * [Show Expired Certificates](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Profile-Defaults#show-expired-certificates)
* [Default Managed Preferences Settings](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Profile-Defaults#default-managed-preferences-settings)
  * [PayloadContent Style](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Profile-Defaults#payloadcontent-style)
* [Default Profile Display Settings](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Profile-Defaults#default-profile-display-settings)
  * [Show Payload Keys](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Profile-Defaults#show-payload-keys)
    * [Hidden](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Profile-Defaults#hidden)
    * [Customized](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Profile-Defaults#customized)
    * [Disabled](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Profile-Defaults#disabled)
    * [Supervised](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Profile-Defaults#supervised)
    * [User Approved](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Profile-Defaults#user-approved)
  * [Show Platform](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Profile-Defaults#show-platform)
    * [iOS](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Profile-Defaults#ios-keys)
    * [macOS](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Profile-Defaults#macos-keys)
    * [tvOS](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Profile-Defaults#tvos-keys)
  * [Show Scope](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Profile-Defaults#show-scope)
    * [User](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Profile-Defaults#user)
    * [System](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Profile-Defaults#system)

![Profile Defaults](https://github.com/erikberglund/ProfileCreator/blob/master/resources/wiki/Preferences_ProfileDefaults.png)

# Default Profile Settings

### Organization Name

Default Setting: `ProfileCreator`

Default organization name to be included in profiles.

### Organization Identifier

Default Setting: `com.github.erikberglund.ProfileCreator`

Default organization identifier to act as a prefix to the PayloadIdentifier.  See [PayloadIdentifier Format](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Advanced#payloadidentifier-format) for more advanced options.

### Disable Optional Keys

### Distribution

![Distribution](https://github.com/erikberglund/ProfileCreator/blob/master/resources/wiki/Preferences_ProfileDefaults_Distribution.png)

Default Setting: Any

### Sign Profile

Default Setting: Disabled

ProfileCreator can be used to sign exported profiles.  This is most valuable when you wish import these profiles into an MDM (see [Uploading Profiles into MDM](https://github.com/erikberglund/ProfileCreator/wiki/Uploading-Profiles-into-MDM) for more info).

If enabled, ProfileCreator will present eligible certificates found in Keychain Access based on the additional preferences below:

* #### Include Certificates from System Keychain

Default Setting: Disabled

By default, ProfileCreator will include certificates from the System Keychain.  

* #### Show Untrusted Certificates

Default Setting: Disabled

By default, ProfileCreator will not display untrusted certificates in the list of signing certificates.  Enable this setting to display these.

* #### Show Expired Certificates

Default Setting: Disabled

By default, ProfileCreator will not display expired certificates in the list of signing certificates.  Enable this setting to display these.

# Default Managed Preferences Settings

### PayloadContent Style

![PayloadContent Style](https://github.com/erikberglund/ProfileCreator/blob/master/resources/wiki/Preferences_ProfileDefaults_PayloadContentStyle.png)

Default Setting: `Profile`

Determines ProfileCreator's default profile style export settings.  Profiles can be exported either in Apple's standard 'Profile' format (for Apple preference domains) or 'MCX' format (for third-party domains).

# Default Profile Display Settings

### Show Payload Keys

#### Hidden (keys)

Default Setting: Disabled

By default, ProfileCreator will not show any hidden preferences that may exist in the payload.  Enable this option to see these hidden preference keys.

#### Customized (keys)

Default Setting: Enabled

Show/hide all customized preference keys.

#### Disabled (keys)

Default Setting: Enabled

Show/hide all disabled preferences keys.

#### Supervised (keys)

Default Setting: Enabled

Show/hide all supervised (iOS) keys.

#### User Approved (keys)

Default Setting: Enabled

Show/hide all user approved / MDM (macOS) keys.

### Show Platform

#### iOS (keys)

Default Setting: Enabled

Show/hide all iOS preference keys.

#### macOS (keys)

Default Setting: Enabled

Show/hide all macOS preference keys.

#### tvOS (keys)

Default Setting: Enabled

Show/hide all tvOS preference keys.

### Show Scope

#### User

Default Setting: Enabled

Show/hide user scope preferences.

#### System

Default Setting: Enabled

Show/hide system scope preferences.