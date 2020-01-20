* [Add Preferences](#add-preferences)
* [Remove Preferences](#remove-preferences)
* [Required Preferences](#required-preferences)
* [Configure Preference Values](#configure-preference-values)
* [Preference Conditions and Exclusions](#preference-conditions-and-exclusions)

### Add Preferences

To add a preference to a payload, click the '+' button to the left of the preference.

![Add Preference](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preferences_AddPreference_Add.png)

If you [switch to the XML view](https://github.com/ProfileCreator/ProfileCreator/wiki/Switch-Profile-Payload-Views), you will note the added preference key.

### Remove Preferences

To remove an added preference from a payload, click the 'x' button to the left of the preference.

![Remove Preference](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preferences_AddPreference_Remove.png)

If you [switch to the XML view](https://github.com/ProfileCreator/ProfileCreator/wiki/Switch-Profile-Payload-Views), you will note the removed preference key.

### Required Preferences

For some payloads, there are a number of preferences that must always be included. These will be listed at the top of the payload.

![Required Preferences](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preferences_Required.png)

### Configure Preference Values

Each preference has a configured type. The most common are `boolean` (true/false), `integer`, and `string`.

**`boolean` (true/false)**

For boolean preference types, click the checkbox to check or uncheck the preference. While it's easy to think of the checked state as 'enabled' and the unchecked state as 'disabled', this is problematic. Think instead in terms of `true` and `false`.

For example, a preferences may have a key named `Enable<some_preference>`, in which case a checked state (`true`) indicates the preference is **enabled**. Conversely, a preference with a key named `Disable<some_preference>` in a checked state (`true`) indicates the preference is **disabled**. *Checked (`true`) does not always mean enabled*.

| Selection               | Value       |
|-------------------------|-------------|
| :ballot_box_with_check: | `true`      |
| :black_large_square:    | `false`     |

**`integer`**

For integer preference types, enter the desired numeric value or select the desired setting from the available dropdown menu.

In some cases, there may be limitations in terms of the numeric range that can be entered for a preference. This range is indicated to the right of the text field.

![Value Range](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preference_Details_ValueRange.png)

**`string`**

For string preference types, enter the desired text in the text field or select the desired setting from the available dropdown menu.

In some cases, there may be limitations in terms how the entered string must be formatted. When the text is highlighted in red, the required format is not met. In the example below, the URL must begin with either `http://` or `https://`.

![Bad Format](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preference_Details_BadFormat.png)
![Good Format](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preference_Details_GoodFormat.png)

### Preference Conditions and Exclusions

In some cases, preference keys will depend on the inclusion of other preference keys. In the example below, the 'Create mobile account at login' preference was added. Because this depends on the 'Enable ADCreateMobileAccountAtLogin Flag' being present as well, this has been added automatically (Condition). Note that the automatically added preference does not have an adjacent 'x' to allow it to be removed.

![Excluded GUI](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preferences_AddPreferences_GUIExcluded2.png)

However, the added preference lists a message indicating the preference and value that is missing or needed is and is greyed out (Exclusion). If left as is, the added preference will be excluded from both an [exported profile](https://github.com/ProfileCreator/ProfileCreator/wiki/Export-a-Profile) or an [exported .plist](https://github.com/ProfileCreator/ProfileCreator/wiki/Export-a-.plist) because of this dependency.

![Excluded GUI](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preferences_AddPreferences_GUIExcluded1.png)

This is also reflected in the [XML view](https://github.com/ProfileCreator/ProfileCreator/wiki/Switch-Profile-Payload-Views). Note that the added preference is absent but the associated required preference is present.

![Excluded XML](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preferences_AddPreferences_XMLExcluded.png)

By resolving the exclusion rule - in this case, setting the 'Enable ADCreateMobileAccountAtLogin Flag' value to `true` - the added preference is no longer greyed out ...

![Resolved GUI](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preferences_AddPreferences_GUIResolved.png)

... and is listed in the [XML view](https://github.com/ProfileCreator/ProfileCreator/wiki/Switch-Profile-Payload-Views).

![Resolved XML](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preferences_AddPreferences_XMLResolved.png)