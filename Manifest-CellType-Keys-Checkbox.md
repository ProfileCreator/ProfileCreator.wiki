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
| [FontWeight](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-Checkbox#fontweight)       | String  | NO  | Only supported value is `Regular`                                |  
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

By default, the checkbox state will be `False`. 

Set this key to `YES` to change the default state.

### Description

If this key is included and not empty, a description label will be added below the checkbox:

![CheckboxDescription](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellVIews/Checkbox/CheckboxDescription.png)

This is a checkbox without a description:

![CheckboxNoDescription](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellVIews/Checkbox/CheckboxNoDescription.png)


### FontWeight

By default, the font weight of the checkbox is **bold**:

![FontWeightBold](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellVIews/Checkbox/CheckboxNoDescription.png)

If this key is set to `Regular`, the title will use the regular font weight for the system font:

![FontWeightRegular](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellVIews/Checkbox/CheckboxFontWeightRegular.png)

### IndentLevel

Indentation can be used to visually group settings together and create a hierarchy.

`IndentLevel` key is set with an Integer to define at what indentation level the current cell should use.

This is an example of checkboxes at three different indentation levels:

![CheckboxIndentLevel](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellVIews/Checkbox/CheckboxIndentLevel.png)

### IndentLeft

### InverseBoolean

### Title

### ValueKeys