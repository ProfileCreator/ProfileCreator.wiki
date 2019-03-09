# Interface

## ProfileCreator Library

![ProfileCreator Library](https://github.com/erikberglund/ProfileCreator/blob/master/resources/wiki/Library_MainWindow_Empty.png)

When launching ProfileCreator for the first time, you will see the main ProfileCreator Library window.  This is where you can create new profiles, view any profiles you've created, and organize your created profiles.

The version of the ProfileCreator application is also displayed in the top right corner.

### Buttons

![Library Buttons](https://github.com/erikberglund/ProfileCreator/blob/master/resources/wiki/Library_Buttons.png)

In the library window, there are two buttons located at the top left of the window:

* A plus button - opens a new ProfileCreator window to start building a new profile.
* A share / upload button - with a created profile selected in the main window, you can use this button to create a `.mobileconfig` file based on your configured profile settings.

### Sidebar

![Library Sidebar](https://github.com/erikberglund/ProfileCreator/blob/master/resources/wiki/Library_Sidebar.png)

In the sidebar, there are two main areas:

1. **All Profiles** - this is where any created profiles can be viewed
2. **Library** - this is where you can create groups and organize your profiles

### Main Window

![Library Main Window w/ Profiles](https://github.com/erikberglund/ProfileCreator/blob/master/resources/wiki/Library_MainWindow_Profile.png)

The main window is where you can see a preview of created profile settings.  At this time however, this functionality is not yet implemented.

Once you have created at least one profile, an additional column will appear when viewing all profiles listing these.

## Profile Builder

There are three main areas in the Profile Builder window:

1. [The Payload Editor](https://github.com/erikberglund/ProfileCreator/wiki/ProfileCreator-Interface#payload-editor)
2. [All Payloads](https://github.com/erikberglund/ProfileCreator/wiki/ProfileCreator-Interface#all-payloads)
3. [Active Payloads](https://github.com/erikberglund/ProfileCreator/wiki/ProfileCreator-Interface#active-payloads)

### Payload Editor

![Profile Editor](https://github.com/erikberglund/ProfileCreator/blob/master/resources/wiki/Builder_General_New1_Highlighted.png)

This is where you can configure the available preferences for each payload.

By default, all new profiles contain a **General** payload (located in the Active Payloads at the top left), which includes general profile-related settings including the name of the profile, its description, the profile scope (system or user), as well as other options.

Payloads may have one or more preference keys that are included/enabled by default.  These preferences will be displayed at the very top of editor.

![Profile Editor Disabled Preferences](https://github.com/erikberglund/ProfileCreator/blob/master/resources/wiki/Builder_General_New2_Highlighted.png)

Below these added preference keys are any available preference keys that are not yet added to the payload.  In order to configure a desired preference, the preference key must first be added to the payload by clicking the + plus button next to the preference.

### All Payloads

All available profile payloads are located at the bottom left of the Profile Builder.  These are organized into four broad categories:

* [Apple Domains](https://github.com/erikberglund/ProfileCreator/wiki/ProfileCreator-Interface#apple-domains)
* [Apple Managed Preferences](https://github.com/erikberglund/ProfileCreator/wiki/ProfileCreator-Interface#apple-managed-preferences)
* [Application Managed Preferences](https://github.com/erikberglund/ProfileCreator/wiki/ProfileCreator-Interface#application-managed-preferences)
* [Custom](https://github.com/erikberglund/ProfileCreator/wiki/ProfileCreator-Interface#custom)

#### Apple Domains

![Apple Domains Payloads](https://github.com/erikberglund/ProfileCreator/blob/master/resources/wiki/Payloads_AppleDomains.png)

This category contains payloads which are defined and well documented by Apple for use on macOS, iOS, tvOS, or a combination of these.  This includes AirPlay, Energy Settings, Wifi, among many others.

All payloads in Apple Domains are organized further based on the devices that support them, whether all three Apple OSs, two of the three, and each individual OS.

#### Apple Managed Preferences

![Apple Managed Preferences Payloads](https://github.com/erikberglund/ProfileCreator/blob/master/resources/wiki/Payloads_AppleManagedPreferences.png)

This category contains all other Apple payloads.

#### Application Managed Preferences

![Application Managed Preferences Payloads](https://github.com/erikberglund/ProfileCreator/blob/master/resources/wiki/Payloads_ApplicationManagedPreferences.png)

This category contains all third-party application payloads.  Community-created payloads (from manifests) will for the most part live here.

#### Custom

![Custom Payloads](https://github.com/erikberglund/ProfileCreator/blob/master/resources/wiki/Payloads_Custom.png)

Add this time, no payloads live in this category.  If you are building and/or testing your own ProfileCreator manifests, you may consider organizing them in this category temporarily to separate them from the other "production" payloads. 

### Active Payloads

![Active Payloads](https://github.com/erikberglund/ProfileCreator/blob/master/resources/wiki/Builder_ActivePayloads_Highlighted.png)

All active (added) payloads are located at the top left of the Profile Builder.  While you can add/enable preferences within a payload, these will not be included in your profile until you add the payload to the profile.

To add a payload to the active payloads, select the desired payload from category list of available payloads and click the **Add** button located at the top right corner.

![Add Payload](https://github.com/erikberglund/ProfileCreator/blob/master/resources/wiki/Builder_PayloadAdd_Highlighted.png)