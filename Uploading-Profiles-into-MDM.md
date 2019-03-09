You may be wondering, "why would I want to upload profiles created with ProfileCreator into an MDM?  My MDM already has a profile builder."

## Pros & Cons

### Pro 1: Manage Individual Apple Domain Preferences 

One of the benefits of creating profiles with ProfileCreator outside of your MDM is that you can choose to manage only certain preferences within a given Apple payload.  Both Apple and MDMs that provide profile GUI tools forcibly include many preferences you may not wish to manage.  As a result, you have to make a lot more decisions about your profiles.

Enabling the Login Window payload in Jamf, for example, requires you to include and make decisions on _all_ available preferences that can be managed by the payload.

In at least one case - the Security & Privacy payload in Jamf -, the specified payload includes an entirely unrelated payload (Login Window), even though it's not within the scope of what you want to manage.  As a result, you can unintentionally create unexpected issues when two profiles are configured to handle the same domain that have a `pfm_interaction` of `exclusive`, as they can't be combined.

### Pro 2: Easily Create Third-Party Application Profiles via the Custom Settings Payload

Because ProfileCreator supports a number of third-party application preferences, rather than having to refer to documentation or do a bit of sleuthing to determine the preferences and values you need to manage, you can simply use the **MCX** profile style and upload the profile directly to your MDM.

Any MCX-formatted profiles will automatically be populated in the Custom Settings payload.  [Click here for how to switch profile styles in Profile Creator](https://github.com/erikberglund/ProfileCreator/wiki/Switch-Profile-Payload-Styles#profile--managed-preference-mcx-options).

This also avoids having to create and maintain separate .plist files to upload into your MDM.

### Pro 3: Add Version Control to Your Profiles

If you have been making changes to profile in your MDM, there's likely not a built-in mechanism for evaluating and logging changes to your profiles.  By using ProfileCreator and saving your profiles in a local repository (so long as they are unsigned), you can maintain a detailed record of all changes made to your profiles.

### Con 1: Apple Domain Read-Only Profiles Can't be Updated

If you choose to sign your profiles made with ProfileCreator, this makes the profiles read-only when uploaded in your MDM.  This can be beneficial because your MDM can't alter the contents of your profile.  However, any time you make changes to the profile you'll need to reupload it, create an entirely new profile in your MDM, and delete the old profile.  This also requires you to reconfigure any device groupings and other profile settings you have surrounding the profile each time.

### Con 2: Apple Domain Read-Only Profiles Can Be Removed by Users

Navigating to the Profiles System Preferences pane, any profiles deployed by your MDM cannot be removed via the GUI.  Read-only profiles deployed by your MDM *can* be removed.  However, once your MDM detects the profile is missing it will automatically redeploy it.

If you happen to restrict users from accessing the Profiles pane, this is a non-issue.

## Creating Read-Only Profiles

If you are trying to manage Apple payloads, then you will need to create read-only profiles in order to upload them into your MDM.  This requires signing your profile(s) created with ProfileCreator.

To do this, it's recommended that you use an Apple Developer ID certificate.  This will need to be installed into Keychain Access on the machine running ProfileCreator.

Note that this is *not* required for third-party payloads.  These would fall under the "Custom Settings" payload, which you can configure by [switching the PayloadContent Style to **MCX**](https://github.com/erikberglund/ProfileCreator/wiki/Switch-Profile-Payload-Styles).

### 1) Get a Certificate

In order to ensure your MDM deploys only the desired preference(s) within your ProfileCreator-built profile, you'll need to make the profile read-only.

### 2) Export a Signed Profile

Do as you normally would when exporting a profile with ProfileCreator.  Before clicking "Save", select the **Sign Profile** checkbox and choose the desired certificate from the list.

### 3) Upload to MDM