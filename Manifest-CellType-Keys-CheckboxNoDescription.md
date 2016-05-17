#### Payload Keys

* [Single Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#single-payload-celltype)
* AvailablePayloadValueTypes: [`Boolean`]

#### Content Keys

| Key              | Type    | Req | Description                                                      | 
|:-----------------|:--------|:----|:-----------------------------------------------------------------|
| DefaultValue     | Boolean | NO  | String pre-populated in the text field                           |
| Enabled          | Boolean | NO  | Wether the checkbox is enabled in the interface                  |
| FontWeight       | String  | NO  | Bold                                                             |
| IndentLevel      | Integer | NO  | Set indentation level. Available values `1 - 5`                  |
| IndentLeft       | Boolean | NO  | If `YES`, indents entire text field to match `CellType` "Left"   |
| Title            | String  | NO  | Title for the `PayloadKey`. If empty, `PayloadKey` is used       |
| ValueKeys        | Dict    | NO  | Dict with all keys matching available values*                    |

\* For any checkbox, the only available keys are `True` and `False`. See [Value Keys](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#value-keys) for more info.