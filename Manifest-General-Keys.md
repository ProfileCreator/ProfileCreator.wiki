The following keys are available to all `ManifestContent` dictionaries: 

| Key                | Type   | Req | Description |
|:-------------------|:-------|:----|:------------|
| Availability       | Array  | NO  | See [Availability](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#availability) |
| Identifier         | String | YES | A globally unique identifier within the manifest. Using a UUID is suggested. |
| CellType           | String | YES | See [CellType Keys](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#celltype-keys) for available cell types and keys |
| ToolTipDescription | String | NO  | Additional description of the manifest content dictionary |

Depending on the value of `CellType`, additional keys and requirement become available. Please see that specific [CellType Key](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#celltype-keys) for more information.