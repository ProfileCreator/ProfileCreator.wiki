The following keys are available to **all** manifest content dictionaries: 

| Key                | Type   | Req | Description |
|:-------------------|:-------|:----|:------------|
| Availability       | Array  | NO  | See [Availability](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#availability) |
| CellType           | String | YES | See [CellType Keys](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#celltype-keys)* |
| Identifier         | String | YES | A globally unique identifier within the manifest |
| ToolTipDescription | String | NO  | Additional description of the manifest content dictionary |

\* Depending on the value of `CellType`, additional keys and requirement become available. Please see that specific [CellType Key](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#celltype-keys) for more information.