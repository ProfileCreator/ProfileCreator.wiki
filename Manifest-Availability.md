# Availability

`Availability` is a special key that may be used in any dictionary inside the manifest. Each dictionary in the array describes additional information, or an "override" to the manifest key and value it's targeting.

The `Availability` array has to be added to the same dictionary as the key it's overriding.

This is used to handle the multiple cases where a payload behaves differently on iOS and OS X, and where payloads or keys were introduced in a specific OS Version.

Best practice is to _disable_ keys and manifests and leave the manifest content dict setting available to everyone. The opposite would be to make the manifest content dict settings as restrictive as possible and then use the availability dict to enable for the os and version it applies to.

## Availability Keys

The following keys are available to all availability dictionaries:

| Key                | Type    | Req | Description |
|:-------------------|:--------|:----|:------------|
| [AvailabilityKey](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#availabilitykey) | String | YES | Sets what key or type this availability dict targets |
| [AvailabilityOS](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#availabilityos) | String | YES | Sets what Operating System this availability dict targets |
| [AvailabilityValue](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#availabilityvalue) | * | NO | Overrides the value of the key set in the `AvailabilityKey`|
| [Available](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#available) | String | NO | Sets if the target of this availability dict is available or not for the selected `AvailabilityOS` |
| [AvailableFrom](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#availablefrom) | String | NO | Version number of `AvailabilityOS` from which the availability dict applies. Default: `0` |
| [AvailableTo](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#availableto) | String | NO | Version number of `AvailabilityOS` to which the availability dict applies. Default: `999` |
| [AvailableIf](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#availableif) | Dict | NO | Adds conditions to when the `AvailabilityValue` should be applied. |

## Availability Key Descriptions

The `Availability` key holds an array of availability dicts and is available to any dict in the manifest. 

It's used to tell the application if the selected key has any special cases that need to handled. Most commonly used to determine which payload keys are available to an OS type, and from and to what OS Version they are useable in.

### AvailabilityKey

This set which key the availability dict targets.

If you want to set the availability of the `Required` key inside a [Manifest Content Dict](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#manifest-content-dictionary-types) you set `Required` as the value of the `AvailabilityKey`.

In the manifest root, `Self` may be used to refer to the entire manifest.

### AvailabilityOS

This key set what OS this availability dict handles. Supported values are:

* `Any` (Special cases, normally either iOS or OSX is set as the `AvailabilityOS`.)
* `iOS`
* `OSX`

### AvailabilityValue

This key acts as an override and will set the value of the `AvailabilityKey` to the defined value.

Common use case is if a payload key is required in one OS and not in the other.

### Available

Sets if the target of this availability dict is available or not for the selected `AvailabilityOS`

Only used when a key or manifest isn't available in one or more operating systems.

### AvailableFrom

This sets a starting version for the selected `AvailabilityOS` from which the `AvailabilityKey` is available. 

If no `AvailableFrom` key is set, it defaults to `0`.

### AvailableTo

This sets an ending version for the selected `AvailabilityOS` to which the `AvailabilityKey` is available. 

If no `AvailableTo` key is set, it defaults to `Latest Version (999)`.

### AvailableIf

This adds conditions other than os to when the AvailabilityValue will be applied.

This is a `Dict` that can contain the following keys:

#### Selection

The Selection keys adds a condition where if the value of the selection manifest content dict (set in the `SelectionIdentifier` is equal to the `SelectionValue`, then the `AvailableIf` returns true and the `AvailabilityValue` is replaced.

| Key                 | Type    | Req | Description |
|:--------------------|:--------|:----|:------------|
| [SelectionIdentifier](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#selectionidentifier) | String  | YES | Identifier for the selection type manifest content dict that should be queried |
| [SelectionValue](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#selectionvalue)      | *       | YES | The value which activates the availability dict |

#### SelectionIdentifier

...

#### SelectionValue

...

## Availability Examples

#### Override the value of a manifest key for a specific OS Version.

If for example a `PayloadKey` is `Required` in OS X, but not in iOS you remove the `Required` key from that `PayloadKey`'s [Manifest Content Dict](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#manifest-content-dictionary-types) and add an availability dict that looks like this:

``` xml
<key>Availability</key>
<array>
	<dict>
		<!-- What key should be modified -->
		<key>AvailabilityKey</key>
		<string>Required</string>
		
		<!-- What os the modification targets -->
		<key>AvailabilityOS</key>
		<string>OSX</string>

		<!-- The new value for the key set in AvailabilityKey under the targeted os -->
		<key>AvailabilityValue</key>
		<true/>
	</dict>
</array>
```

#### Disable a PayloadKey or manifest for a specific OS.
If an entire manifest or a key inside the manifest isn't available in all operating systems, then the ones that doesn't support it have to be disabled using an availability dict that looks like this:

``` xml
<key>Availability</key>
<array>
	<dict>
		<!-- What key should be modified -->
		<key>AvailabilityKey</key>
		<string>Self</string>
		
		<!-- What os the modification targets -->
		<key>AvailabilityOS</key>
		<string>OSX</string>

		<!-- Set 'Available' to false to disable the 'AvailabilityKey' target for the targeted os -->
		<key>Available</key>
		<false/>
	</dict>
</array>
```

#### Change the value of a key depending on the selection in another cell view.

If a selection in aother cell view should determine the value of a key in the current cell view, then you need to add an availability dict in the manifest content dict where the value changes:

``` xml
<key>Availability</key>
<array>
	<dict>
		<!-- What key should be modified -->
		<key>AvailabilityKey</key>
		<string>PayloadType</string>
		
		<!-- What os the modification targets -->
		<key>AvailabilityOS</key>
		<string>OSX</string>

		<!-- Set 'Available' to false to disable the 'AvailabilityKey' target for the targeted os -->
		<key>AvailabilityValue</key>
		<string></string>

		<!-- The condition when this value replacement should happen -->
		<key>AvailableIf</key>
		<dict>

			<!-- The identifier of the selection cell view that determines the value -->
			<key>SelectionIdentifier</key>
			<string></string>

			<!-- The value in the selection cell view that activates the value override -->
			<key></key>
			<string></string>
		</dict>
	</dict>
</array>
```