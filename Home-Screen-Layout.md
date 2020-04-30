## About the Payload

Unique to Apple's Home Screen payload is how Apple differentiates between different pages. To accomplish this, Apple uses an array of `array of dictionaries`.

The `Pages` key is what defines if an app, folder, or webclip appear on the Dock, a particular home screen page, or page within a folder.

Below is an example of two separate iOS Home Screen pages. Note how that within the `Pages` array there are two `array of dictionaries`. Within the first `array of dictionaries` there are two dictionaries which define different apps that exist on the first page.

```xml
<key>Pages</key>
<array>
	<!-- Home Screen Page 1 -->
	<array>
		<!-- App 1 on Page 1 -->
		<dict>
			<key>BundleID</key>
			<string>com.someorg.someappname</string>
			<key>DisplayName</key>
			<string>Some App</string>
			<key>Type</key>
			<string>Application</string>
		</dict>
		<!-- App 2 on Page 1 -->
		<dict>
			<key>BundleID</key>
			<string>com.anotherorg.anotherappname</string>
			<key>DisplayName</key>
			<string>Another App</string>
			<key>Type</key>
			<string>Application</string>
		</dict>
	</array>
	<!-- Home Screen Page 2 -->
	<array>
		<!-- App 1 on Page 2 -->
		<dict>
			<key>BundleID</key>
			<string>com.google.GoogleMobile</string>
			<key>DisplayName</key>
			<string>Google</string>
			<key>Type</key>
			<string>Application</string>
		</dict>
	</array>
</array>
```

This behavior is the same within folders. Below is an example of a folder that lives on the first home screen page with apps on multiple pages in that folder.

```xml
<key>Pages</key>
<array>
	<!-- Home Screen Page 1 -->
	<array>
		<!-- Folder 1 on Page 1 -->
		<dict>
			<key>DisplayName</key>
			<string>An App Folder</string>
			<key>Pages</key>
			<array>
				<!-- Page 1 of Folder 1 -->
				<array>
					<!-- App 1 on Page 1 of Folder 1 -->
					<dict>
						<key>BundleID</key>
						<string>com.someorg.someappname</string>
						<key>DisplayName</key>
						<string>Some App</string>
						<key>Type</key>
						<string>Application</string>
					</dict>
					<!-- App 2 on Page 1 of Folder 1 -->
					<dict>
						<key>BundleID</key>
						<string>com.anotherorg.anotherappname</string>
						<key>DisplayName</key>
						<string>Another App</string>
						<key>Type</key>
						<string>Application</string>
					</dict>
				</array>
				<!-- Page 2 of Folder 1 -->
				<array>
					<!-- App 1 on Page 2 of Folder 1 -->
					<dict>
						<key>BundleID</key>
						<string>com.someotherorg.someotherappname</string>
						<key>DisplayName</key>
						<string>Some Other App</string>
						<key>Type</key>
						<string>Application</string>
					</dict>
				</array>
			</array>
			<key>Type</key>
			<string>Folder</string>
		</dict>
	</array>
</array>
```

## How to Use in ProfileCreator

At the time of this writing, ProfileCreator does not have a way to fully address this XML formatting in a user-friendly way ... but we can get pretty close. As a result, if your MDM supports configuring the Home Screen it will likely be preferable to handle this payload there than with ProfileCreator. Otherwise, read on.

