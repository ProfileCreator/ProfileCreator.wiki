## Payload Keys

* [Single Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#single-payload-celltype)
* AvailablePayloadValueTypes:
 * **Date**

## Content Keys

| Key                   | Type    | Req | Description                                                      | 
|:----------------------|:--------|:----|:-----------------------------------------------------------------|
| [AlignRight](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-DatePicker#alignright) | Boolean | NO  | If `YES`, aligns items from right. |
| [DefaultValue](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-DatePicker#defaultvalue) | Date    | NO  | Date pre-populated in the date picker. |
| [Description](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-DatePicker#description) | String  | NO  | Description for the `PayloadKey`. |
| [IndentLevel](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-DatePicker#indentlevel) | Integer | NO  | Set indentation level. |
| [IndentLeft](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-DatePicker#indentleft) | Boolean | NO  | If `YES`, indents to an application predefined value. |
| [MinValueOffsetDays](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-DatePicker#minvalueoffsetdays) | Integer | NO  | Set earliest date selectable by offset from `now` in days. Can be combined with other offsets |
| [MinValueOffsetHours](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-DatePicker#minvalueoffsethours) | Integer | NO  | Set earliest date selectable by offset from `now` in hours. Can be combined with other offsets |
| [MinValueOffsetMinutes](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-DatePicker#minvalueoffsetminutes) | Integer | NO  | Set earliest date selectable by offset from `now` in minutes. Can be combined with other offsets |
| [ShowInterval](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-DatePicker#showinterval) | Boolean | NO  | If `YES`, shows date interval between now and selection in text  |
| [ShowTime](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-DatePicker#showtime) | Boolean | NO  | If `YES`, shows and allows editing of the hour, minute and seconds |
| [Title](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-DatePicker#title)                 | String  | NO  | Title for the `PayloadKey`. |

## Content Key Information

### AlignRight

If `AlignRight` is set to `YES`, the date picker will aligned with the right edge of the title text:

![DatePickerAlignRight](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellTypeKeys/DatePicker/DatePickerAlignRight.png)

### DefaultValue

The default value of a date picker is the current date.

Use `DefaultValue` to set a custom default value:

![DatePickerDefaultValue](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellTypeKeys/DatePicker/DatePickerDefaultValue.png)

### Description

If this key is included and not empty, a description label will be added below the title:

![DatePickerDescription](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellTypeKeys/DatePicker/DatePickerDescription.png)

If no `Title` is included, only the description and the date picker is shown:

![DatePickerDescriptionNoTitle](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellTypeKeys/DatePicker/DatePickerDescriptionNoTitle.png)

### FontWeight

The default title font weight is **bold**.

Set this key to any of the available font weights below to change the title font weight.

Available Font Weights:  
 * Regular

![FontWeightRegular](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellTypeKeys/DatePicker/DatePickerFontWeightRegular.png)

### IndentLevel

Indentation can be used to visually group settings and create a hierarchy.

Set `IndentLevel` to the desired indentation value:

![DatePickerIndentLevel](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellTypeKeys/DatePicker/DatePickerIndentLevel.png)

### IndentLeft

**This special key might be removed.**

Set `IndentLeft` to indent the cell to an application predefined value.

![DatePickerIndentLeft](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellTypeKeys/DatePicker/DatePickerIndentLeft.png)

### MinValueOffsetDays

### MinValueOffsetHours

### MinValueOffsetMinutes

### ShowInterval

### ShowTime

### Title