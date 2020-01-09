Apple's documentation on the [Login Items payload](https://developer.apple.com/documentation/devicemanagement/loginitemsmanageditems) is not fully accurate. The `Path` key is only required when specifying _local_ apps and items.

Additionally, there are two additional keys - `URL` and `AuthenticateAsLoginUserShortName` - which are available and only applicable for automatically connecting to remote resources. The possible connection schemes are `afp://`, `nfs://`, and `smb://`.

Due to current limitations with ProfileCreator, it's not possible to automatically include only the applicable keys when specifying multiple items in the same Login Items payload. As such, once you have [exported a profile](https://github.com/ProfileCreator/ProfileCreator/wiki/Export-a-Profile) you will need to manually edit it after the fact to remove the extraneous preference keys. This also means that if you are signing your profiles you will have to do this after you've made these removals.

This is obviously not ideal, so you might consider using a LaunchAgent or something like [outset](https://github.com/chilcote/outset) to accomplish the task of automatically launching items on user login.

Review the examples below:

### Keys When Using `Path`

- `Hide`
- `Path`

### Keys When Using `URL`

- `Hide`
- `URL`
- `AuthenticateAsLoginUserShortName`

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>PayloadContent</key>
	<array>
		<dict>
			<key>AutoLaunchedApplicationDictionary-managed</key>
			<array>
				<dict>
					<key>AuthenticateAsLoginUserShortName</key>
					<false/>
					<key>Hide</key>
					<false/>
					<key>URL</key>
					<string>afp://your/remote/location</string>
				</dict>
				<dict>
					<key>Hide</key>
					<true/>
					<key>Path</key>
					<string>/Applications/Google Chrome.app</string>
				</dict>
			</array>
			<key>PayloadDescription</key>
			<string></string>
			<key>PayloadDisplayName</key>
			<string>Login Items:  Managed Items</string>
			<key>PayloadEnabled</key>
			<true/>
			<key>PayloadIdentifier</key>
			<string>com.apple.loginitems.managed.DBFE31CC-F002-43D1-B52F-98679C00FC3E</string>
			<key>PayloadOrganization</key>
			<string>YOUR ORG</string>
			<key>PayloadType</key>
			<string>com.apple.loginitems.managed</string>
			<key>PayloadUUID</key>
			<string>DBFE31CC-F002-43D1-B52F-98679C00FC3E</string>
			<key>PayloadVersion</key>
			<integer>1</integer>
		</dict>
	</array>
	<key>PayloadDescription</key>
	<string></string>
	<key>PayloadDisplayName</key>
	<string>Login Items</string>
	<key>PayloadEnabled</key>
	<true/>
	<key>PayloadIdentifier</key>
	<string>A03037B4-0FAA-4F51-B6EF-8A8EF13930BE</string>
	<key>PayloadOrganization</key>
	<string>YOUR ORG</string>
	<key>PayloadRemovalDisallowed</key>
	<true/>
	<key>PayloadScope</key>
	<string>System</string>
	<key>PayloadType</key>
	<string>Configuration</string>
	<key>PayloadUUID</key>
	<string>F1171A85-E8D8-46E4-A47B-BDC10369F1C9</string>
	<key>PayloadVersion</key>
	<integer>1</integer>
</dict>
</plist>
```