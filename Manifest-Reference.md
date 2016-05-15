#### TextField

Payload Keys:

* [Single Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#single-payload-celltype)
* AvailablePayloadValueTypes: [`String`]

Content Keys:

| Key              | Type    | Req | Description                                                |
|:-----------------|:--------|:----|:-----------------------------------------------------------|
| DefaultValue     | String  | NO  | String pre-populated in the text field                     |
| Description      | String  | NO  | Description for the `PayloadKey`                           |
| PlaceholderValue | String  | NO  | String shown if nothing is entered in the text field       |
| Title            | String  | NO  | Title for the `PayloadKey`. If empty, `PayloadKey` is used |

---
#### TextFieldCheckbox

Payload Keys:

* [Single Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#single-payload-celltype) or [Multiple Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#multiple-payload-celltype)

**Checkbox**  
    * PayloadKeySuffix: Checkbox  
    * AvailablePayloadValueTypesCheckbox: [`Boolean`]

**TextField**  
    * PayloadKeySuffix: TextField  
    * AvailablePayloadValueTypesTextField: [`String`]

Content Keys:

| Key                       | Type    | Req | Description                                                |
|:--------------------------|:--------|:----|:-----------------------------------------------------------|
| DefaultValueCheckbox      | Boolean | NO  | Default state of the checkbox                              |
| DefaultValueTextField     | String  | NO  | String pre-populated in the text field                     |
| Description               | String  | NO  | Description for the `PayloadKey`                           |
| PlaceholderValueTextField | String  | NO  | String shown if nothing is entered in the text field       |
| Title                     | String  | NO  | Title for the `PayloadKey`. If empty, `PayloadKey` is used |

#### TextFieldDaysHoursNoTitle

This `CellKey` is very niched and is used in the general settings for selecting profile removal.

Use of this key should be very rare.

_No additional keys_

#### TextFieldHostPort

| Key                  | Type    | Req | Description                                                |
|:---------------------|:--------|:----|:-----------------------------------------------------------|
| DefaultValueHost     | String  | NO  | String pre-populated in the host text field                |
| DefaultValuePort     | String  | YES | String pre-populated in the port text field                |
| Description          | String  | NO  | Description for the `PayloadKey`                           |
| OptionalHost         | String  | NO  | |
| OptionalPort         | String  | NO  | |
| PayloadKeyHost       | String  | NO  | |
| PayloadKeyPort       | String  | NO  | |
| PayloadParentKeyHost | String  | NO  | |
| PayloadParentKeyPort | String  | NO  | |
| PlaceholderValueHost | String  | NO  | String shown if nothing is entered in the host text field  |
| PlaceholderValuePort | String  | NO  | String shown if nothing is entered in the port text field  |
| RequiredHost         | Boolean | NO  | If set, overrides `Enabled` and `Required` and requires a (correct) value |
| RequiredPort         | Boolean | NO  | If set, overrides `Enabled` and `Required` and requires a (correct) value |
| Title                | String  | NO  | Title for the `PayloadKey`. If empty, `PayloadKey` is used |

#### TextFieldHostPortCheckbox

| Key                  | Type    | Req | Description                                                |
|:---------------------|:--------|:----|:-----------------------------------------------------------|
| DefaultValueCheckbox | Boolean | NO  | Default state of the checkbox                              |
| DefaultValueHost     | String  | NO  | String pre-populated in the host text field                |
| DefaultValuePort     | String  | YES | String pre-populated in the port text field                |
| Description          | String  | NO  | Description for the `PayloadKey`                           |
| PlaceholderValueHost | String  | NO  | String shown if nothing is entered in the host text field  |
| PlaceholderValuePort | String  | NO  | String shown if nothing is entered in the port text field  |
| RequiredHost         | Boolean | NO  | If set, overrides `Enabled` and `Required` and requires a (correct) value |
| RequiredPort         | Boolean | NO  | If set, overrides `Enabled` and `Required` and requires a (correct) value |
| Title                | String  | NO  | Title for the `PayloadKey`. If empty, `PayloadKey` is used |

#### TextFieldNoTitle

Key `PayloadValueType`: *Ignored* ( defaults to `String` )

| Key              | Type    | Req | Description                                                |
|:-----------------|:--------|:----|:-----------------------------------------------------------|
| DefaultValue     | String  | NO  | String pre-populated in the text field                     |
| Description      | String  | NO  | Description for the `PayloadKey`                           |
| IndentLevel      | Integer | NO  | Set indentation level. Available values `1 - 5`                  |
| PlaceholderValue | String  | NO  | String shown if nothing is entered in the text field       |

#### TextFieldNumber

| Key              | Type    | Req | Description                                                        |
|:-----------------|:--------|:----|:-------------------------------------------------------------------|
| DefaultValue     | *       | NO  | Number pre-populated in the text field                             |
| Description      | String  | NO  | Description for the `PayloadKey`                                   |
| MinValue         | *       | NO  | Minimum accepted value. If undefined, `0` is used.                 |
| MaxValue         | *       | NO  | Maximum accepted value. If undefined, `99999` is used.             |
| Unit             | String  | NO  | String to explain what unit (MB, kB, cm etc.) the value represents |
| Title            | String  | NO  | Title for the `PayloadKey`. If empty, `PayloadKey` is used         |

\* Value can be either Integer or Float.

#### TextFieldNumberLeft

| Key              | Type    | Req | Description                                                        |
|:-----------------|:--------|:----|:-------------------------------------------------------------------|
| DefaultValue     | *       | NO  | Number pre-populated in the text field                             |
| Description      | String  | NO  | Description for the `PayloadKey`                                   |
| MinValue         | *       | NO  | Minimum accepted value. If undefined, `0` is used.                 |
| MaxValue         | *       | NO  | Maximum accepted value. If undefined, `99999` is used.             |
| Title            | String  | NO  | Title for the `PayloadKey`. If empty, `PayloadKey` is used         |

\* Value can be either Integer or Float.

#### TextView

Key `PayloadValueType`: *Ignored* ( defaults to `String` )

| Key              | Type    | Req | Description                                                |
|:-----------------|:--------|:----|:-----------------------------------------------------------|
| DefaultValue     | String  | NO  | String pre-populated in the text field                     |
| Description      | String  | NO  | Description for the `PayloadKey`                           |
| PlaceholderValue | String  | NO  | String shown if nothing is entered in the text field       |
| Title            | String  | NO  | Title for the `PayloadKey`. If empty, `PayloadKey` is used |

## Manifest Content Example

This is the manifest content array for the [Calendar](https://github.com/ProfileCreator/ProfileCreator/blob/master/ProfileCreator/Supporting%20Files/ProfileManifests/Apple/com.apple.caldav.account.plist) manifest:

``` xml
<key>ManifestContent</key>
	<array>
		<dict>
			<key>Identifier</key>
			<string>D91E7B0F-2EA0-46C6-B04C-30E443B967A4</string>
			<key>Title</key>
			<string>Account Description</string>
			<key>Optional</key>
			<true/>
			<key>PayloadType</key>
			<string>com.apple.caldav.account</string>
			<key>PayloadKey</key>
			<string>CalDAVAccountDescription</string>
			<key>Description</key>
			<string>The display name of the account</string>
			<key>CellType</key>
			<string>Menu</string>
			<key>ToolTipDescription</key>
			<string>The description of the account</string>
		</dict>
		<dict>
			<key>Availability</key>
			<array>
				<dict>
					<key>AvailabilityKey</key>
					<string>RequiredHost</string>
					<key>AvailabilityOS</key>
					<string>OSX</string>
					<key>AvailabilityValue</key>
					<true/>
				</dict>
			</array>
			<key>Identifier</key>
			<string>D5551825-A8FB-455B-8C16-EFA22E7E728E</string>
			<key>Title</key>
			<string>Account Hostname and Port</string>
			<key>PayloadType</key>
			<string>com.apple.caldav.account</string>
			<key>PayloadKeyHost</key>
			<string>CalDAVHostName</string>
			<key>PayloadKeyPort</key>
			<string>CalDAVPort</string>
			<key>DefaultValuePort</key>
			<string>8443</string>
			<key>Description</key>
			<string>The CalDAV hostname or IP address and port number</string>
			<key>CellType</key>
			<string>TextFieldHostPort</string>
			<key>ToolTipDescription</key>
			<string>The server address and port on which to connect to the server</string>
		</dict>
		<dict>
			<key>Identifier</key>
			<string>6901F6A5-955D-4339-B225-CD1F05634FDD</string>
			<key>Title</key>
			<string>Principal URL</string>
			<key>Optional</key>
			<true/>
			<key>PayloadType</key>
			<string>com.apple.caldav.account</string>
			<key>PayloadKey</key>
			<string>CalDAVPrincipalURL</string>
			<key>Description</key>
			<string>The Principal URL for the CalDAV account</string>
			<key>CellType</key>
			<string>TextField</string>
			<key>ToolTipDescription</key>
			<string>The base URL to the user’s calendar. In OS X this URL is required if the user doesn’t provide a password, because auto-discovery of the service will fail and the account won’t be created</string>
		</dict>
		<dict>
			<key>Availability</key>
			<array>
				<dict>
					<key>AvailabilityKey</key>
					<string>Required</string>
					<key>AvailabilityOS</key>
					<string>OSX</string>
					<key>AvailabilityValue</key>
					<true/>
				</dict>
			</array>
			<key>Identifier</key>
			<string>CC84A191-01D5-4E45-8419-84FCCD456C6D</string>
			<key>Title</key>
			<string>Account Username</string>
			<key>Required</key>
			<true/>
			<key>PayloadType</key>
			<string>com.apple.caldav.account</string>
			<key>PayloadKey</key>
			<string>CalDAVUsername</string>
			<key>PayloadValueType</key>
			<string>String</string>
			<key>Description</key>
			<string>The CalDAV username</string>
			<key>CellType</key>
			<string>TextField</string>
			<key>ToolTipDescription</key>
			<string>The user&apos;s login name</string>
		</dict>
		<dict>
			<key>Identifier</key>
			<string>2D557087-9D64-4BAE-B010-F53A20CC939D</string>
			<key>Title</key>
			<string>Account Password</string>
			<key>Optional</key>
			<true/>
			<key>PayloadType</key>
			<string>com.apple.caldav.account</string>
			<key>PayloadKey</key>
			<string>CalDAVPassword</string>
			<key>Description</key>
			<string>The CalDAV password</string>
			<key>CellType</key>
			<string>TextField</string>
			<key>ToolTipDescription</key>
			<string>The user&apos;s password</string>
		</dict>
		<dict>
			<key>Availability</key>
			<array>
				<dict>
					<key>AvailabilityKey</key>
					<string>Optional</string>
					<key>AvailabilityOS</key>
					<string>OSX</string>
					<key>AvailabilityValue</key>
					<true/>
				</dict>
			</array>
			<key>Identifier</key>
			<string>BBC4CA69-6A61-42FD-88EF-18867C97C18B</string>
			<key>Title</key>
			<string>Use SSL</string>
			<key>PayloadType</key>
			<string>com.apple.caldav.account</string>
			<key>PayloadKey</key>
			<string>CalDAVUseSSL</string>
			<key>PayloadValueType</key>
			<string>Boolean</string>
			<key>DefaultValue</key>
			<true/>
			<key>Description</key>
			<string>Enable Secure Socket Layer communication with CalDAV server</string>
			<key>CellType</key>
			<string>Checkbox</string>
			<key>ToolTipDescription</key>
			<string>Whether or not to use SSL</string>
		</dict>
	</array>
```

# Value Keys

The `ValueKeys` key is used in the [selection](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#selection) type manifest dictionary (whose name contain: `Checkbox`, `PopUpButton` or `SegmentedControl`).

It holds the sub-keys that will be shown depending on the current selection in the UI.

### Value Keys Structure

`ValueKeys` is a dictionary that should contain one key for each of the available strings in the `AvailableValues` array.

(For `Checkbox` dictionaries, there is no 'AvailableValues' key present. The only available keys in the `ValueKeys` dictionary is `True` and `False` corresponding to the checkbox button's state).

### Value Keys Example

This is the `ValueKeys` dict in the `EmailAccountType` content dict from the [Email](https://github.com/ProfileCreator/ProfileCreator/blob/master/ProfileCreator/Supporting%20Files/ProfileManifests/Apple/com.apple.mail.managed.plist) manifest

It's a PopUpButton with two available selections: `POP` and `IMAP`

``` xml
<key>ValueKeys</key>
<dict>
    <key>POP</key>
    <array>
        <dict>
            <key>PayloadValue</key>
            <string>EmailTypePOP</string>
        </dict>
    </array>
    <key>IMAP</key>
    <array>
        <dict>
            <key>PayloadValue</key>
            <string>EmailTypeIMAP</string>
        </dict>
        <dict>
            <key>Identifier</key>
            <string>C85C6D52-CDB8-4A02-AC72-FD6070E636A4</string>
            <key>Optional</key>
            <true/>
            <key>PayloadType</key>
            <string>com.apple.mail.managed</string>
            <key>PayloadKey</key>
            <string>IncomingMailServerIMAPPathPrefix</string>
            <key>Description</key>
            <string>Path Prefix</string>
            <key>CellType</key>
            <string>TextFieldNoTitle</string>
            <key>ToolTipDescription</key>
            <string>CHANGEME</string>
        </dict>
    </array>
</dict>
```

## Value Keys Shared

The `ValueKeysShared` is a dictionary of manifest content dictionaries that can be referenced by multiple selections in the `ValueKeys` dictionary.

The most common use case is when multiple options use the same sub-key(s).

### Value Keys Shared Structure

The `ValueKeysShared` dictionary is populated by one or more manifest content dictionaries and the key used is optional but needs to be unique.

The key used for a dictionary inside `ValueKeysShared` can be referenced inside a 

### Value Keys Shared Example

This is part of the `ValueKeys` and `ValueKeysShared` dicts in the `IncomingMailServerAuthentication` content dict from the [Email](https://github.com/ProfileCreator/ProfileCreator/blob/master/ProfileCreator/Supporting%20Files/ProfileManifests/Apple/com.apple.mail.managed.plist) manifest

It's a PopUpButton with multiple selections, but only: `None`, `Password` and `MD5 Challenge-Response` is included below.

``` xml
<key>ValueKeys</key>
<dict>
    <key>None</key>
    <array>
        <dict>
            <key>PayloadValue</key>
            <string>EmailAuthNone</string>
        </dict>
    </array>
    <key>Password</key>
    <array>
        <dict>
            <key>PayloadValue</key>
            <string>EmailAuthPassword</string>
        </dict>
        
        <!-- This dict defines that the shared manifest content dict 'Password' should be inserted here -->
        <dict>
            <key>SharedKey</key>
            <string>Password</string>
        </dict>
    </array>
    <key>MD5 Challenge-Response</key>
    <array>
        <dict>
            <key>PayloadValue</key>
            <string>EmailAuthCRAMMD5</string>
        </dict>
        
        <!-- This dict defines that the shared manifest content dict 'Password' should be inserted here -->
        <dict>
            <key>SharedKey</key>
            <string>Password</string>
        </dict>
    </array>
    ...
</dict>
<key>ValueKeysShared</key>
<dict>
    <key>Password</key>
    <dict>
        <key>Identifier</key>
        <string>4C899047-9418-4B96-ACBE-4A562D27BD40</string>
        <key>Title</key>
        <string>Password</string>
        <key>PayloadType</key>
        <string>com.apple.mail.managed</string>
        <key>PayloadKey</key>
        <string>IncomingPassword</string>
        <key>Description</key>
        <string>The password for the incoming mail server</string>
        <key>CellType</key>
        <string>TextField</string>
        <key>ToolTipDescription</key>
        <string>Password for the Incoming Mail Server</string>
    </dict>
</dict>
```

# Runtime Keys (Developer)

The following keys might be added to the manifest in memory by the application to keep track of certain internal states. 

**These keys will never be saved, and will be overwritten if found in a manifest file.**

| Key              | Type    | Description                                                        | 
|:-----------------|:--------|:-------------------------------------------------------------------|
| Path             | String  | Local path to the source file                                      |
| ProfileEditor    | *       | Pointer to a currently open ProfileEditor window                   |
| ProfileExporter  | *       | Pointer to a currently open ProfileExport window                   |

# Manifest Linter

There is a built-in linter inside the ProfileCreator application that can scan all manifests and display a detailed report for manifests that haven't been configured correctly or are missing suggested or recommended settings.

Read more about manifest linting here:

* [Manifest Linting](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Linting)