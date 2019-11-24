## Benefits

* [An Easy-to-Use GUI with an XML View](https://github.com/ProfileCreator/ProfileCreator/wiki/Benefits-of-ProfileCreator#an-easy-to-use-gui-with-an-xml-view)
* [Manage Individual Preferences](https://github.com/ProfileCreator/ProfileCreator/wiki/Benefits-of-ProfileCreator#manage-individual-preferences)
* [Manage Third-Party App Preferences w/o the Sleuthing](https://github.com/ProfileCreator/ProfileCreator/wiki/Benefits-of-ProfileCreator#manage-third-party-app-preferences-wo-the-sleuthing)
* [Open-source ProfileManifests Framework based on Apple's Manifest Format](https://github.com/ProfileCreator/ProfileCreator/wiki/Benefits-of-ProfileCreator#open-source-profilemanifests-framework-based-on-apples-manifest-format)
* [Export Configuration Profiles in Both Profile & MCX Styles](https://github.com/ProfileCreator/ProfileCreator/wiki/Benefits-of-ProfileCreator#export-configuration-profiles-in-both-profile-and-mcx-styles)
* [Preference Dependencies](https://github.com/ProfileCreator/ProfileCreator/wiki/Benefits-of-ProfileCreator#preference-dependencies)
* [Profile Code Signing](https://github.com/ProfileCreator/ProfileCreator/wiki/Benefits-of-ProfileCreator#profile-code-signing)
* [Import Profiles into MDM](https://github.com/ProfileCreator/ProfileCreator/wiki/Benefits-of-ProfileCreator#import-profiles-into-mdm)

### An Easy-to-Use GUI with an XML View

At the heart of ProfileCreator is a user-friendly interface which makes it easy to enable and configure desired preferences in just a few clicks.

Additionally, you can seamlessly switch between the graphical interface and the resulting XML code.  For admins, this a very useful tool for quickly seeing what a profile will look like before it's created.  For those less familiar with configuration profiles, this provides a window into what's actually happening behind the scenes when configuring profile preferences.

See how to [switch between graphical and XML views, here](https://github.com/ProfileCreator/ProfileCreator/wiki/Switch-Profile-Payload-Views).

### Manage Individual Preferences 

With ProfileCreator, you can selectively choose only the individual preferences you want to manage!

If you've used either Profile Manager, Apple Configurator 2, or an MDM to build profiles, whenever you enable a preference payload (ex. Login Window) there are many preferences automatically enabled which cannot be removed or left unmanaged.  This poses several challenges:
1. You can't choose just the preferences you wish to manage.
    * For example, it's not possible to enable the preference that allows you to view the hostname, macOS version, and IP address at the loginwindow when the menubar is clicked (`AdminHostInfo`).
2. As a result, you must make decisions for *every* preference in each Apple payload.

In ProfileCreator, simply click the + button next to each preference you want to manage in your configuration profile.

See how to [add & configure preferences, here.](https://github.com/ProfileCreator/ProfileCreator/wiki/Add-%26amp%3B-Configure-Preferences)

### Manage Third-Party App Preferences w/o the Sleuthing

While many third-party applications can be managed with profiles, Profile Manager, Apple Configurator 2, and MDMs via the 'Custom Settings' payload, third-party preferences aren't natively supported.  As a result, it's up to admins to determine the preference keys and values for the apps and services to be managed.

While a number of companies and developers have well-documented preferences (like for [Google Chrome](https://www.chromium.org/administrators/policy-list-3)), it can be challenging to weed through the documentation to determine what preferences to manage.  And for those that aren't documented, it is a time-consuming process to figure out what preference keys and values correspond to each graphical setting.  

ProfileCreator supports third-party apps and services so that anyone can quickly create a profile to manage these supported preferences.

### Open-source ProfileManifests Framework based on Apple's Manifest Format

Powering ProfileCreator is the [ProfileManifests framework](https://github.com/ProfileCreator/ProfileManifests), which supplies all the payloads and preferences within the app.  These manifests are based on [Apple's documented manifest format](https://developer.apple.com/library/archive/documentation/MacOSXServer/Conceptual/Preference_Manifest_Files), however ProfileCreator expands on this.

Anyone who wishes to contribute to the project can fork the [ProfileManifests repo](https://github.com/ProfileCreator/ProfileManifests) and submit a pull request.

### Export Configuration Profiles in Both Profile and MCX Styles

ProfileCreator supports exporting profiles in both Apple's standard profile style, as well as MCX.  If your intention is to import a profile without Apple payloads, you'll want to use MCX, as this is the format used for the 'Custom Settings' payload.

See how to [switch profile payload styles, here](https://github.com/ProfileCreator/ProfileCreator/wiki/Switch-Profile-Payload-Styles).

For how to [import MCX-style profiles into an MDM, click here]().

### Preference Dependencies

In some cases, preferences require other preferences in order to behave correctly.  ProfileCreator will inform you in the GUI if and when a preference requires one or more preferences to also be present and/or have a particular value.

To avoid potential issues, any preferences that have unresolved dependencies will automatically be excluded from exported profiles.

### Profile Code Signing

ProfileCreator can be configured to sign exported profiles with certificates from the Keychain.  By signing a profile, this makes the profile read-only.  This is most useful when you wish to import a profile into an MDM to avoid having the profile altered.

### Import Profiles into MDM 

See [how to create read-only profiles](https://github.com/ProfileCreator/ProfileCreator/wiki/Uploading-Profiles-into-MDM#create-read-only-profiles) for uploading into your MDM.

For third-party preferences (not Apple supported payloads, like Restrictions and Login Window), you can choose to instead [export to a .plist](https://github.com/ProfileCreator/ProfileCreator/wiki/Export-a-.plist) (one for each configured payload) to more easily import preferences into your MDM's 'Custom Settings' payload.

See [export a .plist](https://github.com/ProfileCreator/ProfileCreator/wiki/Export-a-.plist) for more information.