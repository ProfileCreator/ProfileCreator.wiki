* [Required Preferences](#required-preferences)
* [Add Preferences](#add-preferences)
* [Remove Preferences](#remove-preferences)
* [Configure Preference Values](#configure-preference-values)
* [Preference Conditions and Exclusions](#preference-conditions-and-exclusions)

### Required Preferences

For some payloads, there are a number of preferences that must always be included. These will be listed at the top of the payload.

![Required Preferences](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preferences_Required.png)

### Add Preferences

To add a preference to a payload, click the '+' button to the left of the preference.



If you [switch to the XML view](https://github.com/ProfileCreator/ProfileCreator/wiki/Switch-Profile-Payload-Views), you will note the added preference key.

### Remove Preferences

To remove an added preference from a payload, click the 'x' button to the left of the preference.



If you [switch to the XML view](https://github.com/ProfileCreator/ProfileCreator/wiki/Switch-Profile-Payload-Views), you will note the removed preference key.

### Configure Preference Values


### Preference Conditions and Exclusions

In some cases, preference keys will depend on the inclusion of other preference keys. In the example below, the 'Create mobile account at login' preference was added. Because this depends on the 'Enable ADCreateMobileAccountAtLogin Flag' being present as well, this has been added automatically (Condition). Note that the automatically added preference does not have an 'x' 

![Excluded GUI](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preferences_AddPreferences_GUIExcluded2.png)

However, the added preference lists a message indicating the preference and value that is missing or needed is and is greyed out (Exclusion). If left as is, the added preference will be excluded from both an [exported profile](https://github.com/ProfileCreator/ProfileCreator/wiki/Export-a-Profile) or an [exported .plist](https://github.com/ProfileCreator/ProfileCreator/wiki/Export-a-.plist) because of this dependency.

![Excluded GUI](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preferences_AddPreferences_GUIExcluded1.png)

This is also reflected in the [XML view](https://github.com/ProfileCreator/ProfileCreator/wiki/Switch-Profile-Payload-Views). Note that the added preference is absent but the associated required preference is present.

![Excluded XML](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preferences_AddPreferences_XMLExcluded.png)

By resolving the exclusion rule - in this case, setting the 'Enable ADCreateMobileAccountAtLogin Flag' value to `true` - the added preference is no longer greyed out ...

![Resolved GUI](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preferences_AddPreferences_GUIResolved.png)

... and is listed in the [XML view](https://github.com/ProfileCreator/ProfileCreator/wiki/Switch-Profile-Payload-Views).

![Resolved XML](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Preferences_AddPreferences_XMLResolved.png)