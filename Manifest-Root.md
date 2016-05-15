# Manifest Root
The manifest is defined at the root level of the property list by setting a `Title` and a (unique) `Domain` to uniquely identify the manifest. 

It also requires a `ManifestContent` array to describe what payload types and keys are available to include in a profile.

## Root Keys
The following keys are available in the root of the manifest:

| Key                   | Type    | Req | Description                    |
|:----------------------|:--------|:----|:-------------------------------|
| AllowMultiplePayloads | Boolean | NO  | If adding multiple payloads is supported |
| Availability          | Array   | NO  | See [Availability](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#availability) |
| CellType              | String  | YES | The only supported value is `Menu` |
| Domain                | String  | YES | A globally unique reverse-DNS style identifier that identifies the manifest|
| IconName              | String  | NO  | Name of an image included in the application bundle to use as icon |
| IconPath              | String  | NO  | Local path to an image to use as icon |
| IconPathBundle        | String  | NO  | Local path to a bundle with an icon to copy and use as icon |
| ManifestContent       | Array   | YES | Array of manifest content dictionaries |
| PayloadTabTitle       | String  | NO* | *Required if `AllowMultiplePayloads` is set to `YES`. Holds the `Identifier` of a [Manifest Content Dict](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#manifest-content) whose value will be set as title.
| PayloadScope          | Array   | NO  | _Ignored for profiles targeting iOS_. Supported values are: `System` or `User`. Determines the scopes this payload is supported in. Defaults to `User` if key wasn't found or empty.
| PayloadType           | String  | YES | The PayloadType for the payload. If the payload can have multiple PayloadTypes, this has to define the `Identifier` of the GUI element whose value or processor determines which payload type is used. |
| PayloadTypes          | Array   | NO* | *Required if multiple PayloadTypes are available, else ignored.
| Title                 | String  | YES | Title shown in the payload library |

## Root Keys Example

This is the manifest root for the [Calendar](https://github.com/ProfileCreator/ProfileCreator/blob/master/ProfileCreator/Supporting%20Files/ProfileManifests/Apple/com.apple.caldav.account.plist) manifest:

``` xml
<key>CellType</key>
<string>Menu</string>
<key>Domain</key>
<string>com.apple.caldav.account</string>
<key>Title</key>
<string>Calendar</string>
<key>IconName</key>
<string>MenuIconCalendar.png</string>
<key>IconPathBundle</key>
<string>/Applications/Calendar.app</string>
<key>AllowMultiplePayloads</key>
<true/>
<key>PayloadTypes</key>
<array>
	<string>com.apple.caldav.account</string>
</array>
<key>PayloadTabTitle</key>
<string>CC84A191-01D5-4E45-8419-84FCCD456C6D</string>
<key>ManifestContent</key>
    <array>
        ...
    </array>
```