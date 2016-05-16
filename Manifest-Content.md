The `ManifestContent` key holds an array of dictionaries describing what each row in the manifest view of the profile editor should contain. 

## Manifest Content Dictionary Types

There are three types of content dictionaries available:

##### Selection

The selection dictionary type _may_ contain nested dictionaries (sub-keys) that become available depending on the selection in the UI. The following `CellType` values have the possibility to provide nested keys:

<pre>
Any CellType whose name contain: <b>Checkbox</b>, <b>PopUpButton</b> or <b>SegmentedControl</b>
</pre>

The `Checkbox` and `PopUpButton` types can also simultaneously conform to the [payload]() dictinary type.

##### Payload

The payload type define one or more payload keys and also describe how the payload value input should be presented to the user.

##### Payload Value

The payload value type is only available in selection type manifest dictionaries. It's only allowed in the `ValueKeys` array when the selection itself defines a `PayloadKey` and it's state determine the value of that key.

The payload value content dictionary may only contain one key-value pair:

| Key                | Type    | Req | Description                                                |
|:-------------------|:--------|:----|:-----------------------------------------------------------|
| PayloadValue       | *       | YES | The value used in the profile when parent item is selected |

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