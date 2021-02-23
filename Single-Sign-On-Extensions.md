Single-Sign On Extensions (SSOE) are a feature of iOS 13+ and macOS 10.15+.

Rather than try and build a lot of clever logic in the SSOE manifest, the table below is to serve as a guide for known SSOEs.

## SSOE Info Table

Name | Extension Identifier | Team Identifier | Type | Realm | Hosts
------------ |------------ | ------------- | ------------- | ------------- | -------------
Apple Kerberos | com.apple.AppSSOKerberos.KerberosExtension | apple | Credential | <Kerberos Realm> | [ <Host Domains> ]
NoMAD 2 | menu.nomad.nomad.nomadssoe | VRPY9KHGX6 | Credential | NOMAD.MENU | [ .nomad.menu ]


## Relevant Documentation

- Apple Kerberos
  - [Apple Kerberos Profile Documentation](https://developer.apple.com/documentation/devicemanagement/extensiblesinglesignonkerberos)
  - [Using Apple's Kerberos SSOE](https://support.apple.com/guide/deployment-reference-macos/single-sign-on-extension-apdac83c038d/web)
  - [Using Kerberos SSOE on macOS](https://support.apple.com/guide/deployment-reference-macos/kerberos-sso-extension-with-macos-apda229e0b96/1/web)
- NoMAD 2
  - [Example Profile](https://gitlab.com/Mactroll/nomad2/-/blob/main/Sample%20Configs/NoMAD%202%20SSOE%20Sample.mobileconfig)