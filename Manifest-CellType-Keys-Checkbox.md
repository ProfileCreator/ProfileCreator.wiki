## Payload Keys

* [Single Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#single-payload-celltype)
* AvailablePayloadValueTypes:
 * **Boolean**

## Content Keys

| Key              | Type    | Req | Description                                                      | 
|:-----------------|:--------|:----|:-----------------------------------------------------------------|
| [AlignRight](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-Checkbox#alignright)       | Boolean | NO  | If `YES`, aligns items from right. |
| [DefaultValue](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-Checkbox#defaultvalue)     | Boolean | NO  | Default state of the checkbox. |
| [Description](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-Checkbox#description)      | String  | NO  | Description for the `PayloadKey`. |
| [FontWeight](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-Checkbox#fontweight)       | String  | NO  | Only supported value is `Regular`. |  
| [IndentLevel](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-Checkbox#indentlevel)      | Integer | NO  | Set indentation level. |
| [IndentLeft](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-Checkbox#indentleft)       | Boolean | NO  | If `YES`, indents to an application predefined value. |
| [InverseBoolean](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-Checkbox#inverseboolean)   | Boolean | NO  | If `YES`, inverse the checkbox value on export. |
| [ListItem](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-Checkbox#listitem) | Boolean | NO | If `YES`, reduce height of the cell to simulate a list. |
| [Title](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-Checkbox#title)            | String  | NO  | Title for the `PayloadKey`. |
| [ValueKeys](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-Checkbox#valuekeys)        | Dict    | NO  | Dict with all keys matching available values*. |

\* Available keys are the literal strings: `True` and: `False`. See [Value Keys](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Value-Keys) for more info.

## Content Key Information

### AlignRight

If `AlignRight` is set to `YES`, the ui elements will be aligned right instead of left:

![CheckboxAlignRight](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellTypeKeys/Checkbox/CheckboxAlignRight.png)

```xml
<key>AlignRight</key>
<true/>
```

### DefaultValue

The default state of a checkbox is off (`False`).

If `DefaultValue` is set to `YES`, the default state will be on (`True`):

![CheckboxDefaultValue](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellTypeKeys/Checkbox/CheckboxDefaultValueYES.png)

```xml
<key>DefaultValue</key>
<true/>
```

### Description

If this key is included and not empty, a description label will be added below the checkbox:

![CheckboxDescription](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellTypeKeys/Checkbox/CheckboxDescription.png)

```xml
<key>Description</key>
<string>Description</string>
```

### FontWeight

The default title font weight is **bold**.

Set this key to any of the available font weights below to change the title font weight.

Available Font Weights:  
 * Regular

![FontWeightRegular](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellTypeKeys/Checkbox/CheckboxFontWeightRegular.png)

```xml
<key>FontWeight</key>
<string>Regular</string>
```

### IndentLevel

Indentation can be used to visually group settings and create a hierarchy.

Set `IndentLevel` to the desired indentation value:

![CheckboxIndentLevel](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellTypeKeys/Checkbox/CheckboxIndentLevel.png)

```xml
<key>IndentLevel</key>
<integer>2</integer>
```

### IndentLeft

**This special key might be removed.**

Set `IndentLeft` to indent the cell to an application predefined value.

![CheckboxIndentLeft](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellTypeKeys/Checkbox/CheckboxIndentLeft.png)

```xml
<key>IndentLeft</key>
<true/>
```

### InverseBoolean

If `InverseBoolean` is set to `YES`, the value written to the profile will be the opposite of the checkbox state.

```xml
<key>InverseBoolean</key>
<true/>
```

### ListItem

If `YES`, reduce the whitespace between this cell and the one above to group items as a list.

_Note: If key `Description` is present and not empty, this key will be ignored._

```xml
<key>ListItem</key>
<true/>
```

### Title

Set `Title` to the desired title to be shown in the UI.

```xml
<key>Title</key>
<string>Checkbox</string>
```

### ValueKeys