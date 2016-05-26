## Payload Keys

* [Single Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#single-payload-celltype)
* AvailablePayloadValueTypes:
 * **Boolean**

## Content Keys

| Key              | Type    | Req | Description                                                      | 
|:-----------------|:--------|:----|:-----------------------------------------------------------------|
| [AlignRight](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-Checkbox#alignright)       | Boolean | NO  | If `YES`, aligns checkbox from right instead of left             |
| [DefaultValue](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-Checkbox#defaultvalue)     | Boolean | NO  | Default state of the checkbox                                    |
| [Description](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-Checkbox#description)      | String  | NO  | Description for the `PayloadKey`                                 |
| FontWeight       | String  | NO  | Only supported value is `Regular`                                |  
| IndentLevel      | Integer | NO  | Set indentation level. Available values `1 - 5`                  |
| IndentLeft       | Boolean | NO  | If `YES`, indents entire text field to match `CellType` "Left"   |
| InverseBoolean   | Boolean | NO  | If `YES`, inverse the checkbox value in the exported profile (i.e a checked checkbox will output as `False`). Only available to `Boolean` payload types. |
| Title            | String  | NO  | Title for the `PayloadKey`. If empty, `PayloadKey` is used       |
| ValueKeys        | Dict    | NO  | Dict with all keys matching available values*                    |

\* For any checkbox, the only available keys are `True` and `False`. See [Value Keys](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#value-keys) for more info.

## Content Keys Information

### AlignRight

By default, the checkbox will be located to the left of the title text:

![AlignLeft](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellVIews/Checkbox/CheckboxAlignLeft.png)

If the `AlignRight` key is set to `YES`, the checkbox will be located to the right of the title text:

![AlignRight](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellVIews/Checkbox/CheckboxAlignRight.png)

### DefaultValue

By default, the default checkbox state will be `False`. Set this key to `YES` to change the default state.

### Description



### FontWeight

### IndentLevel

### IndentLeft

### InverseBoolean

### Title

### ValueKeys