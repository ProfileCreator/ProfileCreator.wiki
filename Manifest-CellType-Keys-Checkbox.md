## Payload Keys

* [Single Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#single-payload-celltype)
* AvailablePayloadValueTypes:
 * **Boolean**

## Content Keys

| Key              | Type    | Req | Description                                                      | 
|:-----------------|:--------|:----|:-----------------------------------------------------------------|
| [AlignRight](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-Checkbox#alignright)       | Boolean | NO  | If `YES`, aligns checkbox from right instead of left |
| [DefaultValue](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-Checkbox#defaultvalue)     | Boolean | NO  | Default state of the checkbox |
| [Description](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-Checkbox#description)      | String  | NO  | Description for the `PayloadKey` |
| [FontWeight](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-Checkbox#fontweight)       | String  | NO  | Only supported value is `Regular` |  
| [IndentLevel](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-Checkbox#indentlevel)      | Integer | NO  | Set indentation level. |
| [IndentLeft](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-Checkbox#indentleft)       | Boolean | NO  | If `YES`, indents entire text field to match `CellType` "Left" |
| [InverseBoolean](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-Checkbox#inverseboolean)   | Boolean | NO  | If `YES`, inverse the checkbox value in the exported profile. |
| [Title](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-Checkbox#title)            | String  | NO  | Title for the `PayloadKey`. If empty, `PayloadKey` is used |
| [ValueKeys](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-Checkbox#valuekeys)        | Dict    | NO  | Dict with all keys matching available values* |

\* For any checkbox, the only available keys are `True` and `False`. See [Value Keys](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#value-keys) for more info.

## Content Keys Information

### AlignRight

If `AlignRight` is set to `YES`, the checkbox will be located to the right of the title text:

![CheckboxAlignRight](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellVIews/Checkbox/CheckboxAlignRight.png)

### DefaultValue

The default state of a Checkbox is off (`False`).

If `DefaultValue` is set to `YES`, the default will be state will be on (`True`):

![CheckboxDefaultValue](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellVIews/Checkbox/CheckboxDefaultValueYES.png)

### Description

If this key is included and not empty, a description label will be added below the checkbox:

![CheckboxDescription](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellVIews/Checkbox/CheckboxDescription.png)

### FontWeight

The default title font weight is **bold**.

Set this key to any of the available font weights below to change the title font weight.

Available Font Weights:  
 * Regular

![FontWeightRegular](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellVIews/Checkbox/CheckboxFontWeightRegular.png)

### IndentLevel

Indentation can be used to visually group settings and create a hierarchy.

Set `IndentLevel` to the desired indentation value:

![CheckboxIndentLevel](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellVIews/Checkbox/CheckboxIndentLevel.png)

### IndentLeft

**This special key might be removed.**

Set `IndentLeft` to indent the cell to an application predefined value.

![CheckboxIndentLeft](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellVIews/Checkbox/CheckboxIndentLeft.png)

### InverseBoolean

If `InverseBoolean` is set to `YES`, the value written to the profile will be the opposite of the checkbox state.

### Title

Set `Title` to the desired title to be shown in the UI.

### ValueKeys