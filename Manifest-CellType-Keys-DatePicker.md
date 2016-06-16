## Payload Keys

* [Single Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#single-payload-celltype)
* AvailablePayloadValueTypes:
 * **Date**

## Content Keys

| Key                   | Type    | Req | Description                                                      | 
|:----------------------|:--------|:----|:-----------------------------------------------------------------|
| [AlignRight](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-DatePicker#alignright) | Boolean | NO  | If `YES`, aligns items from right. |
| [AlignTitle](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-DatePicker#aligntitle) | String  | NO  | Only supported values: `Right`, `Left`. |
| [DefaultValue](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-DatePicker#defaultvalue) | Date    | NO  | Date pre-populated in the date picker. |
| [Description](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-DatePicker#description) | String  | NO  | Description for the `PayloadKey`. |
| [IndentLevel](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-DatePicker#indentlevel) | Integer | NO  | Set indentation level. |
| [IndentLeft](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-DatePicker#indentleft) | Boolean | NO  | If `YES`, indents to an application predefined value. |
| [MinValueOffsetDays](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-DatePicker#minvalueoffsetdays) | Integer | NO  | Set earliest date selectable by offset from `now` in days. Can be combined with other offsets |
| [MinValueOffsetHours](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-DatePicker#minvalueoffsethours) | Integer | NO  | Set earliest date selectable by offset from `now` in hours. Can be combined with other offsets |
| [MinValueOffsetMinutes](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-DatePicker#minvalueoffsetminutes) | Integer | NO  | Set earliest date selectable by offset from `now` in minutes. Can be combined with other offsets |
| [ShowDate](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-DatePicker#showdate) | Boolean | NO  | If `NO`, hides date selection in date picker. |
| [ShowInterval](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-DatePicker#showinterval) | Boolean | NO  | If `YES`, shows date interval between now and selection in text  |
| [ShowTime](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-DatePicker#showtime) | Boolean | NO  | If `YES`, shows and allows editing of the hour, minute and seconds |
| [Title](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-CellType-Keys-DatePicker#title)                 | String  | NO  | Title for the `PayloadKey`. |

## Content Key Information

### AlignRight

If `AlignRight` is set to `YES`, the ui elements will be aligned right instead of left:

![DatePickerAlignRight](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellTypeKeys/DatePicker/DatePickerAlignRight.png)

```xml
<key>AlignRight</key>
<true/>
```

### AlignTitle

*Note: This key requires `Title` to be present and not empty, else it will be ignored*.

Use `AlignTitle` to align the date picker with the title's first baseline.

Available Values:

 * **Right**  
 Set the date picker directly to the right of the title:

![DatePickerAlignTitleRight](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellTypeKeys/DatePicker/DatePickerAlignTitleRight.png)

```xml
<key>Title</key>
<string>DatePickerAlignTitleRight</string>
<key>AlignTitle</key>
<string>Right</string>
```

 * **Left**  
 Set the date picker directly to the left of the title:

![DatePickerAlignTitleLeft](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellTypeKeys/DatePicker/DatePickerAlignTitleLeft.png)

```xml
<key>Title</key>
<string>DatePickerAlignTitleLeft</string>
<key>AlignTitle</key>
<string>Right</string>
```

### DefaultValue

The default value of a date picker is the current date.

Use `DefaultValue` to set a custom default value:

![DatePickerDefaultValue](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellTypeKeys/DatePicker/DatePickerDefaultValue.png)

```xml
<key>DefaultValue</key>
<date>1984-01-24T08:00:00Z</date>
```

### Description

If this key is included and not empty, a description label will be added below the title:

![DatePickerDescription](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellTypeKeys/DatePicker/DatePickerDescription.png)

```xml
<key>Title</key>
<string>DatePickerWithDescription</string>
<key>Description</key>
<string>Description</string>
```

If no `Title` is included, only the description and the date picker is shown:

![DatePickerDescriptionNoTitle](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellTypeKeys/DatePicker/DatePickerDescriptionNoTitle.png)

```xml
<key>Description</key>
<string>Description</string>
```

### FontWeight

The default title font weight is **bold**.

Set this key to any of the available font weights below to change the title font weight.

Available Font Weights:  
 * Regular

![FontWeightRegular](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellTypeKeys/DatePicker/DatePickerFontWeightRegular.png)

```xml
<key>FontWeight</key>
<string>Regular</string>
```

### IndentLevel

Indentation can be used to visually group settings and create a hierarchy.

Set `IndentLevel` to the desired indentation value:

![DatePickerIndentLevel](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellTypeKeys/DatePicker/DatePickerIndentLevel.png)

```xml
<key>IndentLevel</key>
<integer>2</integer>
```

### IndentLeft

**This special key might be removed.**

Set `IndentLeft` to indent the cell to an application predefined value.

![DatePickerIndentLeft](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellTypeKeys/DatePicker/DatePickerIndentLeft.png)

```xml
<key>IndentLeft</key>
<true/>
```

### MinValueOffsetDays

Set `MinValueOffsetDays` to force the earliest date/time selectable to the offset from current date/time in specified days:

![DatePickerOffsetDays](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellTypeKeys/DatePicker/DatePickerMinValueOffsetDays.png)

```xml
<key>MinValueOffsetDays</key>
<integer>2</integer>
```

This key can be combined with the other offsets.

### MinValueOffsetHours

Set `MinValueOffsetHours` to force the earliest date/time selectable to the offset from current date/time in specified hours:

![DatePickerOffsetHours](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellTypeKeys/DatePicker/DatePickerMinValueOffsetHours.png)

```xml
<key>MinValueOffsetHours</key>
<integer>12</integer>
```

This key can be combined with the other offsets.

### MinValueOffsetMinutes

Set `MinValueOffsetMinutes` to force the earliest date/time selectable to the offset from current date/time in specified minutes:

![DatePickerOffsetMinutes](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellTypeKeys/DatePicker/DatePickerMinValueOffsetMinutes.png)

```xml
<key>MinValueOffsetMinutes</key>
<integer>30</integer>
```

This key can be combined with the other offsets.

### ShowDate

If `ShowDate` is present and set to `NO`, and `ShowTime` is set to `YES` the date picker only shows time selection:

![DatePickerShowTime](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellTypeKeys/DatePicker/DatePickerShowTimeNoDate.png)

```xml
<key>ShowTime</key>
<true/>
<key>ShowDate</key>
<false/>
```

If both `ShowDate` and `ShowTime` is set to `NO`, the date picker will just show the date input.

### ShowInterval

If `ShowInterval` is set to `YES`, the time interval between the current date and the selected date is shown in text beside the date picker.

```xml
<key>ShowInterval</key>
<true/>
```

### ShowTime

If `ShowTime` is set to `YES`, the date picker will be expanded to allow setting time:

![DatePickerShowTime](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellTypeKeys/DatePicker/DatePickerShowTime.png)

```xml
<key>ShowTime</key>
<true/>
```

If `ShowTime` is set to `YES` and `ShowDate` is present is set to `NO`, the date picker only shows time selection:

![DatePickerShowTime](https://github.com/ProfileCreator/ProfileCreatorResources/blob/master/Screenshots/CellTypeKeys/DatePicker/DatePickerShowTimeNoDate.png)

```xml
<key>ShowTime</key>
<true/>
<key>ShowDate</key>
<false/>
```

If both `ShowDate` and `ShowTime` is set to `NO`, the date picker will just show the date input.

### Title

If this key is included and not empty, a title label will be added:

```xml
<key>Title</key>
<string>DatePicker</string>
```