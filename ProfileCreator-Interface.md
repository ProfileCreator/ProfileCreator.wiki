# Interface

* [ProfileCreator Library](#profilecreator-library)
  * [Buttons](#buttons)
  * [Sidebar](#sidebar)
  * [Main Window](#main-window)
* [Profile Builder](#profile-builder)
  * [Payload Editor](#payload-editor)
  * [All Payloads](#all-payloads)
    * [Apple Domains](#apple-domains)
    * [Apple Managed Preferences](#apple-managed-preferences)
    * [Application Managed Preferences](#application-managed-preferences)
    * [Custom](#custom)
  * [Active Payloads](#active-payloads)
  * [Preferences](#preferences)
  * [Segments](#segments)

## ProfileCreator Library

![ProfileCreator Library](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Library_MainWindow_Empty.png)

When launching ProfileCreator for the first time, you will see the main ProfileCreator Library window.  This is where you can create new profiles, view any profiles you've created, and organize your created profiles.

The version of the ProfileCreator application is also displayed in the top right corner.

### Buttons

![Library Buttons](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Library_Buttons.png)

In the library window, there are two buttons located at the top left of the window:

* A plus button - opens a new ProfileCreator window to start building a new profile.
* A share / upload button - with a created profile selected in the main window, you can use this button to create a `.mobileconfig` file based on your configured profile settings.

[Back to top](#interface)

### Sidebar

![Library Sidebar](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Library_Sidebar.png)

In the sidebar, there are two main areas:

1. **All Profiles** - this is where any created profiles can be viewed
2. **Library** - this is where you can create groups and organize your profiles

[Back to top](#interface)

### Main Window

![Library Main Window w/ Profiles](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Library_MainWindow_Profile.png)

The main window is where you can see a preview of created profile settings.  At this time however, this functionality is not yet implemented.

Once you have created at least one profile, an additional column will appear when viewing all profiles listing these.

[Back to top](#interface)

## Profile Builder

There are three main areas in the Profile Builder window:

1. [The Payload Editor](#payload-editor)
2. [All Payloads](#all-payloads)
3. [Active Payloads](#active-payloads)

### Payload Editor

![Profile Editor](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Builder_General_New1_Highlighted.png)

This is where you can configure the available preferences for each payload.

By default, all new profiles contain a **General** payload (located in the Active Payloads at the top left), which includes general profile-related settings including the name of the profile, its description, the profile scope (system or user), as well as other options.

Payloads may have one or more preference keys that are included/enabled by default.  These preferences will be displayed at the very top of editor.

![Profile Editor Disabled Preferences](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Builder_General_New2_Highlighted.png)

Below these added preference keys are any available preference keys that are not yet added to the payload.  In order to configure a desired preference, the preference key must first be added to the payload by clicking the + plus button next to the preference.

[Back to top](#interface)

### All Payloads

All available profile payloads are located at the bottom left of the Profile Builder.  These are organized into four broad categories:

* [Apple Domains](#apple-domains)
* [Apple Managed Preferences](#apple-managed-preferences)
* [Application Managed Preferences](#application-managed-preferences)
* [Custom](#custom)

#### Apple Domains

![Apple Domains Payloads](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Payloads_AppleDomains.png)

This category contains payloads which are defined and well documented by Apple for use on macOS, iOS, tvOS, or a combination of these.  This includes AirPlay, Energy Settings, Wi-Fi, among many others.

All payloads in Apple Domains are organized further based on the devices that support them, whether all three Apple OSs, two of the three, and each individual OS.

[Back to top](#interface)

#### Apple Managed Preferences

![Apple Managed Preferences Payloads](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Payloads_AppleManagedPreferences.png)

This category contains all other Apple payloads.

[Back to top](#interface)

#### Application Managed Preferences

![Application Managed Preferences Payloads](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Payloads_ApplicationManagedPreferences.png)

This category contains all third-party application payloads.  Community-created payloads (from manifests) will for the most part live here.

[Back to top](#interface)

#### Custom

![Custom Payloads](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Payloads_Custom.png)

Add this time, no payloads live in this category.  If you are building and/or testing your own ProfileCreator manifests, you may consider organizing them in this category temporarily to separate them from the other "production" payloads. 

[Back to top](#interface)

### Active Payloads

![Active Payloads](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Builder_ActivePayloads_Highlighted.png)

All active (added) payloads are located at the top left of the Profile Builder.  While you can add/enable preferences within a payload, these will not be included in your profile until you add the payload to the profile.

To add a payload to the active payloads, select the desired payload from category list of available payloads and click the **Add** button located at the top right corner.

![Add Payload](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Builder_PayloadAdd_Highlighted.png)

[Back to top](#interface)

### Preferences

For more information on adding & configuring preferences, please see this [wiki page](https://github.com/ProfileCreator/ProfileCreator/wiki/Add-&-Configure-Preferences).

For more information on the various preference options & details, please see this [wiki page](https://github.com/ProfileCreator/ProfileCreator/wiki/Preference-Details).

[Back to top](#interface)

### Segments

Within the [Profile Builder](#profile-builder), there may be one or more segments (or menu structures) to organize and separate preferences. These typically reflect the structure as displayed within the application's own preference menu, or the official documentation. Menus do not tend to go more than 2 levels deep.

![Segments 1](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Builder_Payload_Segments1.png)

![Segments 2](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Builder_Payload_Segments2.png)

[Back to top](#interface)