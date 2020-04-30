- [About the Payload](#about-the-payload)
- [How to Use in ProfileCreator](#how-to-use-in-profilecreator)

## About the Payload

Unique to Apple's Home Screen Layout payload is how Apple differentiates between different pages. To accomplish this, Apple uses an array of `array of dictionaries`.

The `Pages` key is what defines if an app, folder, or webclip appear on the Dock, a particular home screen page, or page within a folder.

Below is an example of two separate iOS Home Screen Layout pages. Note how that within the `Pages` array there are two `array of dictionaries`. Within the first `array of dictionaries` there are two dictionaries which define different apps that exist on the first page.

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

This behavior is the same within folders. Below is an example of a folder that lives on the first home screen page with apps on multiple pages within that folder.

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

At the time of this writing, ProfileCreator does not have a way to fully address this XML formatting in a user-friendly way ... but we can get pretty close. As a result, if your MDM supports configuring the Home Screen it will likely be preferable to handle this payload there than with ProfileCreator. Otherwise, read on for instructions on how to properly manipulate the XML formatting.

Use the + button to add items and define each as desired: either as an app, folder, or webclip. If specifying an app, include the app's Bundle Identifier; for a folder, include a folder name; for a webclip, provide the URL. Do this for either the home page(s) and/or the Dock.

With each item added, [export the profile](https://github.com/ProfileCreator/ProfileCreator/wiki/Export-a-Profile).

With the profile exported, open the .mobileconfig file in your text editor of choice.

For each page you want on the Home Screen, add an opening and closing array tag: `<array> </array>`. The example below only adds 1 page.

**Before**
```xml
<key>Pages</key>
<array>
	<dict>
		<key>BundleID</key>
		<string>com.someorg.someapp</string>
		<key>DisplayName</key>
		<string></string>
		<key>Pages</key>
		<array/>
		<key>Type</key>
		<string>App</string>
		<key>URL</key>
		<string></string>
	</dict>
	<dict>
		<key>BundleID</key>
		<string></string>
		<key>DisplayName</key>
		<string>A Folder</string>
		<key>Pages</key>
		<array/>
		<key>Type</key>
		<string>Folder</string>
		<key>URL</key>
		<string></string>
	</dict>
</array>
```

**After**
```xml
<key>Pages</key>
<array>
	<!-- Added array for Page 1 -->
	<array>
	</array>
	<dict>
		<key>BundleID</key>
		<string>com.someorg.someapp</string>
		<key>DisplayName</key>
		<string></string>
		<key>Pages</key>
		<array/>
		<key>Type</key>
		<string>App</string>
		<key>URL</key>
		<string></string>
	</dict>
	<dict>
		<key>BundleID</key>
		<string></string>
		<key>DisplayName</key>
		<string>A Folder</string>
		<key>Pages</key>
		<array/>
		<key>Type</key>
		<string>Folder</string>
		<key>URL</key>
		<string></string>
	</dict>
</array>
```

With the arrays added for each desired page, cut the entire dictionary for the desired apps, folders, and webclips you wish to have on each. In the example below, both the app and folder are moved to page 1.

**Before**
```xml
<key>Pages</key>
<array>
	<!-- Home Screen Page 1 -->
	<array>
	</array>
	<dict>
		<key>BundleID</key>
		<string>com.someorg.someapp</string>
		<key>DisplayName</key>
		<string></string>
		<key>Pages</key>
		<array/>
		<key>Type</key>
		<string>App</string>
		<key>URL</key>
		<string></string>
	</dict>
	<dict>
		<key>BundleID</key>
		<string></string>
		<key>DisplayName</key>
		<string>A Folder</string>
		<key>Pages</key>
		<array/>
		<key>Type</key>
		<string>Folder</string>
		<key>URL</key>
		<string></string>
	</dict>
</array>
```

**After** 
```xml
<key>Pages</key>
<array>
	<!-- Home Screen Page 1 -->
	<array>
		<!-- Moved App 1 on Page 1 -->
		<dict>
			<key>BundleID</key>
			<string>com.someorg.someapp</string>
			<key>DisplayName</key>
			<string></string>
			<key>Pages</key>
			<array/>
			<key>Type</key>
			<string>App</string>
			<key>URL</key>
			<string></string>
		</dict>
		<!-- Moved Folder 1 on Page 1 -->
		<dict>
			<key>BundleID</key>
			<string></string>
			<key>DisplayName</key>
			<string>A Folder</string>
			<key>Pages</key>
			<array/>
			<key>Type</key>
			<string>Folder</string>
			<key>URL</key>
			<string></string>
		</dict>
	</array>
</array>
```

If you wish to move any apps or webclips into folders, you will need to replace the empty array tag (`<array/>`) with opening and closing array tags and a contained array tags for each desired page in the folder. In the example below, the app is moved into the folder onto a page.

**Before**
```xml
<key>Pages</key>
<array>
	<!-- Home Screen Page 1 -->
	<array>
		<!-- App 1 on Page 1 -->
		<dict>
			<key>BundleID</key>
			<string>com.someorg.someapp</string>
			<key>DisplayName</key>
			<string></string>
			<key>Pages</key>
			<array/>
			<key>Type</key>
			<string>App</string>
			<key>URL</key>
			<string></string>
		</dict>
		<!-- Folder 1 on Page 1 -->
		<dict>
			<key>BundleID</key>
			<string></string>
			<key>DisplayName</key>
			<string>A Folder</string>
			<key>Pages</key>
			<array/>
			<key>Type</key>
			<string>Folder</string>
			<key>URL</key>
			<string></string>
		</dict>
	</array>
</array>
```

**After**
```xml
<key>Pages</key>
<array>
	<!-- Home Screen Page 1 -->
	<array>
		<!-- Folder 1 on Page 1 -->
		<dict>
			<key>BundleID</key>
			<string></string>
			<key>DisplayName</key>
			<string>A Folder</string>
			<key>Pages</key>
			<array>
				<!-- Added array to create Page 1 in Folder 1 -->
				<array>
					<!-- Moved App 1 to Page 1 in Folder 1 -->
					<dict>
						<key>BundleID</key>
						<string>com.someorg.someapp</string>
						<key>DisplayName</key>
						<string></string>
						<key>Pages</key>
						<array/>
						<key>Type</key>
						<string>App</string>
						<key>URL</key>
						<string></string>
					</dict>
				</array>
			</array>
			<key>Type</key>
			<string>Folder</string>
			<key>URL</key>
			<string></string>
		</dict>
	</array>
</array>
```

Lastly, remove any of the keys with blank / unused values.

**Before**
```xml
<key>Pages</key>
<array>
	<!-- Home Screen Page 1 -->
	<array>
		<!-- Folder 1 on Page 1 -->
		<dict>
			<key>BundleID</key>
			<string></string>
			<key>DisplayName</key>
			<string>A Folder</string>
			<key>Pages</key>
			<array>
				<!-- Page 1 in Folder 1 -->
				<array>
					<!-- App 1 on Page 1 in Folder 1 -->
					<dict>
						<key>BundleID</key>
						<string>com.someorg.someapp</string>
						<key>DisplayName</key>
						<string></string>
						<key>Pages</key>
						<array/>
						<key>Type</key>
						<string>App</string>
						<key>URL</key>
						<string></string>
					</dict>
				</array>
			</array>
			<key>Type</key>
			<string>Folder</string>
			<key>URL</key>
			<string></string>
		</dict>
	</array>
</array>
```

**After**
```xml
<key>Pages</key>
<array>
	<!-- Home Screen Page 1 -->
	<array>
		<!-- Folder 1 on Page 1 -->
		<dict>
			<key>DisplayName</key>
			<string>A Folder</string>
			<key>Pages</key>
			<array>
				<!-- Page 1 in Folder 1 -->
				<array>
					<!-- App 1 on Page 1 in Folder 1 -->
					<dict>
						<key>BundleID</key>
						<string>com.someorg.someapp</string>
						<key>Type</key>
						<string>App</string>
					</dict>
				</array>
			</array>
			<key>Type</key>
			<string>Folder</string>
		</dict>
	</array>
</array>
```

Save your profile. Now the .mobileconfig file should have the correct formatting to configure and organize the desired apps, folders, and webclips.