### Profile & Managed Preference (MCX) Options

By default, all added preference keys are formatted in **Profile** style.  This style is required for all Apple Domain payloads.

The other available style is **MCX**.  This style is required for managing third-party preferences and falls under Apple's "Custom Setting" payload.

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