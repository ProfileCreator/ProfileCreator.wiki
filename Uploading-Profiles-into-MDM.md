You may be wondering, "why would I want to upload profiles created with ProfileCreator into an MDM?  My MDM already has a profile builder."

* [Pros & Cons](#pros--cons)
* [Create Read-Only Profiles](#create-read-only-profiles)
* [Jamf Behavior](#jamf-behavior)

## Pros & Cons

### Pro 1: Manage Individual Apple Domain Preferences 

[Click here](https://github.com/ProfileCreator/ProfileCreator/wiki/Benefits-of-ProfileCreator#manage-individual-preferences) for more info.

### Pro 2: Easily Create Third-Party Application Profiles via the Custom Settings Payload

Because ProfileCreator supports a number of third-party application preferences, rather than having to refer to documentation or do a bit of sleuthing to determine the preferences and values you need to manage, you can simply use the **MCX** profile style and upload the profile directly to your MDM.

Any MCX-formatted profiles will automatically be populated in the Custom Settings payload.  [Click here for how to switch profile styles in ProfileCreator](https://github.com/ProfileCreator/ProfileCreator/wiki/Switch-Profile-Payload-Styles#profile--managed-preference-mcx-options).

Alternatively, you can choose to export preferences as a plist.  See [this page](https://github.com/ProfileCreator/ProfileCreator/wiki/Export-a-.plist) for more info.

### Pro 3: Add Version Control to Your Profiles

If you have been making changes to profile in your MDM, there's likely not a built-in mechanism for evaluating and logging changes to your profiles.  By using ProfileCreator and saving your profiles in a local repository (so long as they are unsigned), you can maintain a detailed record of all changes made to your profiles.

### Con 1: Apple Domain Read-Only Profiles Can't be Updated

If you choose to sign your profiles made with ProfileCreator, this makes the profiles read-only when uploaded in your MDM.  This can be beneficial because your MDM can't alter the contents of your profile.  However, any time you make changes to the profile you'll need to reupload it, create an entirely new profile in your MDM, and delete the old profile.  This also requires you to reconfigure any device groupings and other profile settings you have surrounding the profile each time.

### Con 2: Apple Domain Read-Only Profiles Can Be Removed by Users

Navigating to the Profiles System Preferences pane, any profiles deployed by your MDM cannot be removed via the GUI.  Read-only profiles deployed by your MDM *can* be removed by users (so long as they have admin rights).  However, once your MDM detects the profile is missing, it will automatically redeploy it.

If you happen to restrict users from accessing the Profiles pane, this is a non-issue.

## Create Read-Only Profiles

If you are trying to manage Apple payloads, then you will need to create read-only profiles in order to upload them into your MDM.  This requires signing your profile(s) created with ProfileCreator.

To do this, it's recommended that you use an Apple Developer ID certificate.  This will need to be installed into Keychain Access on the machine running ProfileCreator.

Note that this is *not* required for third-party payloads, as this would fall under the "Custom Settings" payload, which you can configure by [switching the PayloadContent Style to **MCX**](https://github.com/ProfileCreator/ProfileCreator/wiki/Switch-Profile-Payload-Styles).

### 1) Get a Certificate

In order to ensure your MDM deploys only the desired preference(s) within your ProfileCreator-built profile, you'll need to make the profile read-only.

### 2) Prevent Users from Removing the Profile

By default, profiles distributed via your MDM will not allow your users to remove them. If you wish to do the same for externally created and signed profiles, you will need to add and enable an additional preference in the 'General' payload: `Prevent users from removing the profile (Supervised)`.

![Removal 1](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Builder_MDM_PreventRemoval1.png)
![Removal 2](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Builder_MDM_PreventRemoval2.png)

### 3) Export a Signed Profile

If you have not created a certificate or need help signing profiles, refer to [this blog post](https://www.macblog.org/post/signing-configuration-profiles/).

Do as you normally would when [exporting a profile](https://github.com/ProfileCreator/ProfileCreator/wiki/Export-a-Profile) with ProfileCreator.  Before clicking "Save", select the **Sign Profile** checkbox and choose the desired certificate from the list.

### 4) Upload to MDM

## Jamf Behavior

When importing profiles into Jamf, there are a number of things to note:

**There will likely be no payloads listed in the profile**.  This is normal behavior.

**Making a profile read-only by signing it outside of Jamf does not mean Jamf can't deploy the profile**.  Jamf can push it, it just can't modify its contents. For example, if you don't [mark the profile as non-removable](#2-prevent-users-from-removing-the-profile) in ProfileCreator, Jamf won't change this for you.