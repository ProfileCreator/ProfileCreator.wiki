* [Developer](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Advanced#developer)
  * [Show Developer menu in menu bar](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Advanced#show-developer-menu-in-menu-bar)
* [Payload Identifier](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Advanced#payload-identifier)
  * [ProfileIdentifier Format](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Advanced#profileidentifier-format)
  * [PayloadIdentifier Format](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Advanced#payloadidentifier-format)

![Advanced](https://github.com/erikberglund/ProfileCreator/blob/master/resources/wiki/Preferences_Advanced.png)

# Developer

### Show Developer menu in menu bar

Default Setting: Disabled

If you wish to contribute to the project, enable this preference.  This will allow you build new or update existing manifests.  With the Developer menu available, you can manually trigger ProfileCreator to reload them.

![Developer Menu](https://github.com/erikberglund/ProfileCreator/blob/master/resources/wiki/Menu_Developer.png)

# Payload Identifier

### ProfileIdentifier Format

Default Setting: `%ORGID%.%UUID%`

This setting defines the format with which the profile's `PayloadIdentifier` will be created. 

> The `PayloadIdentifier` value is only created once using this format when the profile is created. This is to avoid changing the identifier which is used by the system to know if a profile is already installed or not.

The following variables are supported for the profile's `PayloadIdentifier` format string:

| Variable  | Inserted Value |
|-----------|-------------|
| `%ORGID%` | The default Organization Identifier set in the application settings under `Payload Defaults` |
| `%UUID%`  | The value for the profile's `PayloadUUID` key. |

### PayloadIdentifier Format

Default Setting: `%ROOTID%.%TYPE%.%UUID%`

This setting defines the format with which each payload's `PayloadIdentifier` will be created.

> The `PayloadIdentifier` value is only created once using this format when the payload is first added to the profile. This is to avoid changing the identifier which is used by the system to know if a payload is already installed or not.

The following variables are supported for the payload's `PayloadIdentifier` format string:

| Variable   | Inserted Value |
|------------|-------------|
| `%ROOTID%` | The value for the profile's `PayloadIdentifier` key. |
| `%TYPE%`   | The value for the payload's `PayloadType` key. |
| `%UUID%`   | The value for the payload's `PayloadUUID` key. |
| `%NAME%`   | The default value for the payload's `PayloadDisplayName` key.<br><br>_NOTE: All whitespaces will be replaced with the `_` character._|