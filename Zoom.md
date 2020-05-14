## About Zoom

As of this writing, Zoom does not support management of its app preferences with Configuration Profiles.  Zoom is therefore included in ProfileCreator in order to more easily configure [these known preferences](https://support.zoom.us/hc/en-us/articles/115001799006-Mass-Deployment-with-Preconfigured-Settings-for-Mac#h_40df938d-107f-4c0b-87f6-f831b31a76b7) so they can be [exported as a .plist](https://github.com/ProfileCreator/ProfileCreator/wiki/Export-a-.plist).

You can deploy the .plist by building a PKG which installs it in `/Library/Preferences/`, or simply for reference to bring them into your configuration management system (Chef, Puppet, Ansible, Salt, etc.).