#### Payload Keys

* [Single Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#single-payload-celltype)
* AvailablePayloadValueTypes: [`Date`]

#### Content Keys

| Key                   | Type    | Req | Description                                                      | 
|:----------------------|:--------|:----|:-----------------------------------------------------------------|
| DefaultValue          | Date    | NO  | Date pre-populated in the date picker                            |
| Description           | String  | NO  | Description for the `PayloadKey`                                 |
| IndentLevel           | Integer | NO  | Set indentation level. Available values `1 - 5`                  |
| IndentLeft            | Boolean | NO  | If `YES`, indents entire text field to match `CellType` "Left"   |
| MinValueOffsetDays    | Integer | NO  | Set earliest date selectable by offset from `now` in days. Can be combined with other offsets |
| MinValueOffsetHours   | Integer | NO  | Set earliest date selectable by offset from `now` in hours. Can be combined with other offsets |
| MinValueOffsetMinutes | Integer | NO  | Set earliest date selectable by offset from `now` in minutes. Can be combined with other offsets |
| ShowDateInterval      | Boolean | NO  | If `YES`, shows date interval between now and selection in text  |
| ShowDateTime          | Boolean | NO  | If `YES`, shows and allows editing of the hour, minute and seconds |
| Title                 | String  | NO  | Title for the `PayloadKey`. If empty, `PayloadKey` is used       |