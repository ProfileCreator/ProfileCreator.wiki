* [Profile & Managed Preference (MCX) Options](https://github.com/erikberglund/ProfileCreator/wiki/Switch-Profile-Payload-Styles#profile--managed-preference-mcx-options)
  * [Switch Styles](https://github.com/erikberglund/ProfileCreator/wiki/Switch-Profile-Payload-Styles#switch-styles)
  * [Profile vs. MCX Formatting](https://github.com/erikberglund/ProfileCreator/wiki/Switch-Profile-Payload-Styles#profile-vs-mcx-formatting)

## Profile & Managed Preference (MCX) Options

By default, all added preference keys are formatted in **Profile** style.  This style is required for all Apple Domain payloads.

The other available style is **MCX**.  This style is required for managing third-party preferences.  If a profile created by ProfileCreator is formatted this way and uploaded into an MDM, the configured preferences will be listed under the "Custom Settings" payload.

Be sure to choose the correct style!

### Switch Styles

In the builder window, click the gear icon.  From the menu, select the drop-down menu adjacent to "PayloadContent Styles" and select the desired option.

![Profile Styles](https://github.com/erikberglund/ProfileCreator/blob/master/resources/wiki/Builder_ProfileStyles.png)

### Profile vs. MCX Formatting

See the examples below for the difference in formatting between Profile & MCX:

**Profile**
```
<dict>
	<key>PayloadDisplayName</key>
	<string>AirServer</string>
	<key>PayloadIdentifier</key>
	<string>com.github.erikberglund.ProfileCreator.67971F66-4F25-439E-ADD9-BC3B2FC8F720.com.pratikkumar.airserver-mac</string>
	<key>PayloadType</key>
	<string>com.pratikkumar.airserver-mac</string>
	<key>PayloadUUID</key>
	<string></string>
	<key>PayloadVersion</key>
	<integer>1</integer>
</dict>
```

**MCX**
```
<dict>
	<key>PayloadContent</key>
	<dict>
		<key>com.pratikkumar.airserver-mac</key>
		<dict>
			<key>Forced</key>
			<array>
				<dict>
					<key>mcx_preference_settings</key>
					<dict>
						<key>PayloadContent</key>
						<dict>
							<key>com.pratikkumar.airserver-mac</key>
							<dict>
								<key>Forced</key>
								<array>
									<dict>
										<key>mcx_preference_settings</key>
										<dict/>
									</dict>
								</array>
							</dict>
						</dict>
					</dict>
				</dict>
			</array>
		</dict>
	</dict>
	<key>PayloadDisplayName</key>
	<string>AirServer</string>
	<key>PayloadIdentifier</key>
	<string>com.github.erikberglund.ProfileCreator.67971F66-4F25-439E-ADD9-BC3B2FC8F720.com.pratikkumar.airserver-mac</string>
	<key>PayloadType</key>
	<string>com.apple.ManagedClient.preferences</string>
	<key>PayloadUUID</key>
	<string></string>
	<key>PayloadVersion</key>
	<integer>1</integer>
</dict>
```