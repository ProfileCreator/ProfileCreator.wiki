For managing third-party payloads, like Google Chrome, it's much easier to instead [export to a .plist](https://github.com/ProfileCreator/ProfileCreator/wiki/Export-a-.plist) and upload this file into the 'Custom Settings' (MCX) payload, rather than [create a read-only profile](https://github.com/ProfileCreator/ProfileCreator/wiki/Uploading-Profiles-into-MDM#create-read-only-profiles).  This makes it easier to update managed preferences over time, as well as upload these changes into your MDM.

### 1) Export preferences as a .plist

[Per this wiki page](https://github.com/ProfileCreator/ProfileCreator/wiki/Export-a-.plist).

It's best to save this to a central location that you can version control, unless you already have something in place through your MDM.

### 2) Create & Configure your MDM Profile

Per your MDM vendor.

### 3) Upload the .plist to the Custom Settings (MCX) Payload