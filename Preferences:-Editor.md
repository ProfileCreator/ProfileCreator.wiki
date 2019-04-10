* [Editor](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Editor#Editor)
  * [Show Disabled Keys Separator](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Editor#show-disabled-keys-separator)
  * [Show Segmented Controls](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Editor#show-segmented-controls)
  * [Show Payload Key as Title](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Editor#show-payload-key-as-title)
* [XML](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Editor#XML)
  * [Syntax Highlight Theme](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Editor#syntax-highlight-theme)
  * [Background Color](https://github.com/erikberglund/ProfileCreator/wiki/Preferences:-Editor#background-color)

# Editor

![Editor](https://github.com/erikberglund/ProfileCreator/blob/master/resources/wiki/Preferences_Editor.png)

### Show Disabled Keys Separator

Default Setting: Enabled

By default, ProfileCreator will display a visual separator between added preference keys in a payload and those that are disabled.  Set this to 'false' to hide this separator.

Whether or not this preference is enabled, disabled preferences will have a grey background.  Added preferences will have a white background.

> Note that when a preference payload has a menu organizing preferences into different tabs, even with the Disabled Keys Separator enabled this separator will *not* appear.

### Show Segmented Controls

Default Setting: Enabled



### Show Payload Key as Title

Default Setting: Disabled

By default, if a preference within a manifest has a `pfm_title` configured, this will be displayed in the profile editor as the preference name rather than the real preference key name (`pfm_name`).  If you would instead prefer to see the preference names as they actually are, set this preference to 'true'.

# XML

### Syntax Highlight Theme

Default Setting: kimbie.dark

Configures the text syntax colors in the XML view.

### Background Color

Default Setting: White (#ffffff)

Configures the background color in the XML view.