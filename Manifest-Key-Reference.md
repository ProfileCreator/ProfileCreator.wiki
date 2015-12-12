## Manifest Key Reference
This file is a reference for all keys used in a profile manifest. 

For detailed instructions on how to create a profile manifest, read here: Link 

## Index
* [Manifest anatomy](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Key-Reference#manifest-anatomy)
* [Key Reference](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Key-Reference#key-reference)
* [Key Description](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Key-Reference#key-description)
* [Example Manifest](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Key-Reference#example-manifest)

## Manifest anatomy
The manifest file is a property list that describes to ProfileCreator what settings are available for a certain profile type.

### Menu
At the root of the manifest file are the settings for the menu item of the profile.

### Settings
The key `DomainKeys` is an array that contains all settings for the profile, where each setting is defined in it's own `Dict`.

## Key Reference 

### Menu
These are all keys available when defining the menu part of the manifest

| Key         | Type       | Description |
|:------------|:-----------|:------------|
| Required    | Boolean    |             |
| Enabled     | Boolean    |             |
| Title       | String     |             |
| Description | String     |             |
| Domain      | String     |             |
| CellType    | String     | The only value available is `Menu` |

## Key Description

## Example Manifest