You may be wondering, "why would I want to upload profiles created with ProfileCreator into an MDM?  My MDM already has a profile builder."

## Pros & Cons

### Pro: Manage Individual Apple Domain Preferences 

One of the benefits of creating profiles with ProfileCreator outside of your MDM is that you can choose to manage only certain preferences within a given Apple payload.  Both Apple and MDMs that provide profile GUI tools forcibly include many preferences you may not wish to manage.  As a result, you have to make a lot more decisions about your profiles.

Enabling the Login Window payload in Jamf, for example, requires you to include and make decisions on _all_ available preferences that can be managed by the payload.

In at least one case - the Security & Privacy payload in Jamf -, the specified payload includes an entirely unrelated payload (Login Window), even though it's not within the scope of what you want to manage.  As a result, you can unintentionally create unexpected issues when two profiles are configured to handle the same domain that have a `pfm_interaction` of `exclusive`, as they can't be combined.

### Con: Read-Only Profiles Can't be Updated



## Creating Read-Only Profiles

If you are trying to manage Apple payloads, then you will need to create read-only profiles in order to upload them into your MDM.  This requires signing your profile(s) created with ProfileCreator.

To do this, it's recommended that you use an Apple Developer ID certificate.  This will need to be installed into Keychain Access on the machine running ProfileCreator.

Note that this is not required for third-party payloads.  These would fall under the "Custom Settings" payload, which you can configure by [switching the PayloadContent Style to **MCX**](https://github.com/erikberglund/ProfileCreator/wiki/Switch-Profile-Payload-Styles).

### 1) Get a Certificate

In order to ensure your MDM deploys only the desired preference(s) within your ProfileCreator-built profile, you'll need to make the profile read-only.

### 2) Export a Signed Profile

Do as you normally would when exporting a profile with ProfileCreator.  Before clicking "Save", select the **Sign Profile** checkbox and choose the desired certificate from the list.

### 3) Upload to MDM