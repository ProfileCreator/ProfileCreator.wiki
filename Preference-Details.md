There are a number of details that can be associated with preferences within a payload.  Many of these are displayed in the graphical interface, while others are only available by reviewing the payload manifest.

* [Description](https://github.com/ProfileCreator/ProfileCreator/wiki/Preference-Details#description)
* [Deprecation](https://github.com/ProfileCreator/ProfileCreator/wiki/Preference-Details#deprecation)
* [Documentation](https://github.com/ProfileCreator/ProfileCreator/wiki/Preference-Details#documentation)
* [Minimum App Version](https://github.com/ProfileCreator/ProfileCreator/wiki/Preference-Details#minimum-app-version)
* [Minimum OS Version](https://github.com/ProfileCreator/ProfileCreator/wiki/Preference-Details#minimum-os-version)
* [Note](https://github.com/ProfileCreator/ProfileCreator/wiki/Preference-Details#note)
* [Preference Key Name](https://github.com/ProfileCreator/ProfileCreator/wiki/Preference-Details#preference-key-name)
* [Preference Key Friendly Name](https://github.com/ProfileCreator/ProfileCreator/wiki/Preference-Details#preference-key-friendly-name)
* [Preference Default Value](https://github.com/ProfileCreator/ProfileCreator/wiki/Preference-Details#preference-default-value)

### Description
[`description`](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format): 

Brief description about what the preference manages.

### Deprecation
[`pfm_app_deprecated`](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format), [`pfm_ios_deprecated`](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format), [`pfm_macos_deprecated`](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format), [`pfm_tvos_deprecated `](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format)

Displayed adjacent to the preference name when either the app or OS has deprecated a particular preference. Wherever possible, additional details are provided about the preference(s) to use instead.

![Deprecation](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preference_Details_Deprecated.png)

### Documentation
[`pfm_documentation_url`](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format):

![Documentation](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preference_Details_Documentation.png)

A small book icon that when clicked navigates to the configured documentation URL for the preference or payload.

### Minimum App Version
[`pfm_app_min`](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format):

![App min](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preference_Details_MinApp.png)

### Minimum OS Version
[`pfm_ios_min`](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format), [`pfm_macos_min`](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format), [`pfm_tvos_min`](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format):

### Note
[`pfm_note`](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format): 

![Note](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preference_Details_Note.png)

Provides additional information and/or anecdotes regarding the preference.

### Preference Key Name
[`pfm_name`](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format):

![Key Name](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preference_Details_KeyName.png)

The actual name of the preference.  By default, a friendly preference name is displayed if present.  You can show the actual preference name by clicking the friendly preference name, hovering your mouse cursor over the preference name, or changing your settings to reveal 

### Preference Key Friendly Name
[`pfm_title`](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format):

![Key Name Friendly](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preference_Details_KeyNameFriendly.png)

### Preference Default Value
[`pfm_default`](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format):

![Preference Default Value](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preference_Details_ValueDefault.png)

Where applicable, preferences have a defined default value based on the available documentation.  If not defined, this is usually enabled (checked) or in the case of a text field is blank.