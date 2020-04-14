## Index

There are a number of details that can be associated with preferences within a payload.  Many of these are displayed in the graphical interface, while others are only available by reviewing the payload manifest.

* [Description](#description)
* [Deprecation](#deprecation)
* [Documentation](#documentation)
* [Domain](#domain)
* [Drag-and-Drop Preferences](#drag-and-drop-preferences)
* [Minimum App Version](#minimum-app-version)
* [Minimum OS Version](#minimum-os-version)
* [Note](#note)
* [Preference Key Name](#preference-key-name)
* [Preference Key Friendly Name](#preference-key-friendly-name)
* [Preference Default Value](#preference-default-value)
* [Preference Value Range](#preference-value-range)
* [Preference Value Placeholder](#preference-value-placeholder)
* [Preference Value Units](#preference-value-units)

### Description
[`pfm_description`](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format), [`pfm_description_reference`](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format): 

Brief description to provide basic information about what a preference manages. In the absence of a configured `pfm_description`, `pfm_description_reference` is shown instead, which is typically more detailed and taken directly from the official documentation.

![Description](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preference_Details_Description.png)

[Back to top](#index)

### Deprecation
[`pfm_app_deprecated`](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format), [`pfm_ios_deprecated`](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format), [`pfm_macos_deprecated`](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format), [`pfm_tvos_deprecated `](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format)

Displayed adjacent to a preference name when either the app or OS has deprecated it. Some preferences listed as deprecated have a known future deprecation date and are not *yet* deprecated. Wherever possible, additional details are provided about the preference(s) to use instead and/or when the preference is to be officially deprecated.

![Deprecation](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preference_Details_Deprecated.png)

[Back to top](#index)

### Documentation
[`pfm_documentation_url`](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format):

A small book icon that when clicked navigates to the configured documentation URL for the preference or payload. In some cases, the only documentation URL that exists is at the root level of the payload, which is not accessible from the GUI at this time.  [Enable the Developer menu](https://github.com/ProfileCreator/ProfileCreator/wiki/Preferences:-Advanced#show-developer-menu-in-menu-bar) to quickly access manifest files for more documentation info.

![Documentation](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preference_Details_Documentation.png)
![Root Documentation URL](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preference_Details_DocumentationRoot.png)

[Back to top](#index)

### Domain

Identical to the PayloadIdentifier, the reverse-DNS-style identifier for the payload.  For example, the domain of the Wi-Fi payload is `com.apple.wifi.managed`. This can be quickly accessed by clicking the name of the payload at the top of the Profile Builder.

![Domain 1](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Builder_Payload_Domain1.png)

![Domain 2](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Builder_Payload_Domain2.png)

[Back to top](#index)

### Drag-and-Drop Preferences

Some of preferences have a drag-and-drop interface. This can be identified by the icon to the bottom right. Alternatively, you can use the 'Add' or 'Import' button to navigate the file menu to the appropriate file type.

![Drag and Drop 1](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Builder_Payload_Import1.png)

![Drag and Drop 2](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Builder_Payload_Import2.png)

![Drag and Drop 3](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Builder_Payload_Import3.png)

[Back to top](#index)

### Minimum App Version
[`pfm_app_min`](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format):

The minimum version of the app that supports a given preference.

![App min](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preference_Details_MinApp.png)

[Back to top](#index)

### Minimum OS Version
[`pfm_ios_min`](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format), [`pfm_macos_min`](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format), [`pfm_tvos_min`](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format):

The minimum OS version that supports a given preference.  

![Min iOS](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preference_Details_MiniOS.png)
![Min macOS](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preference_Details_MinmacOS.png)

[Back to top](#index)

### Note
[`pfm_note`](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format): 

Provides additional information and/or anecdotes regarding the preference.

![Note](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preference_Details_Note.png)

[Back to top](#index)

### Preference Key Name
[`pfm_name`](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format):

The actual name of the preference.  By default, a friendly preference name is displayed if present.  You can show the actual preference name by clicking the friendly preference name (key name is listed in orange), hovering your mouse cursor over the preference name, or [changing your settings](https://github.com/ProfileCreator/ProfileCreator/wiki/Preferences:-Payloads#show-domain-as-title) to show the key name by default instead.

![Key Name](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preference_Details_KeyName.png)
![Key Name Hover](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preference_Details_KeyNameHover.png)

[Back to top](#index)

### Preference Key Friendly Name
[`pfm_title`](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format):

A friendly preference name. When configured, this is displayed for preferences rather than the actual preference key name used to manage it.

![Key Name Friendly](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preference_Details_KeyNameFriendly.png)

[Back to top](#index)

### Preference Default Value
[`pfm_default`](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format):

Where applicable, preferences have a defined default value based on the available documentation.  If not defined, this is usually enabled (checked) or in the case of a text field is blank.

![Preference Default Value](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preference_Details_ValueDefault.png)

[Back to top](#index)

### Preference Value Range
[`pfm_range_min`](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format), [`pfm_range_max`](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format):

For numeric preference values, defines the available value range.

![Preference Value Range](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preference_Details_ValueRange.png)

[Back to top](#index)

### Preference Value Placeholder

[`pfm_value_placeholder`](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format):

Placeholder value for the key. Placeholder value is never included in the exported payload, it's only used to show an example value.

![Preference Value Placeholder](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preference_Details_ValuePlaceholder.png)

[Back to top](#index)

### Preference Value Units

[`pfm_value_unit`](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format):

Supplies additional information about the preference value format (ex. milliseconds, days, etc.)

![Preference Value Units](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preference_Details_ValueUnit.png)

[Back to top](#index)