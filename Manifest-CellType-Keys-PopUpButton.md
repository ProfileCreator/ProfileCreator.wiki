### Payload Keys

* [Single Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#single-payload-celltype) or [Multiple Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#multiple-payload-celltype)
* AvailablePayloadValueTypes: [`Boolean`, `String`]

#### Content Keys

| Key              | Type    | Req | Description                                                      | 
|:-----------------|:--------|:----|:-----------------------------------------------------------------|
| AvailableValues  | Array   | YES | Array of titles (strings) for the items in the pop up button     |
| DefaultValue     | String  | NO  | Title from `AvailableValues` that should be selected by default  |
| Description      | String  | NO  | Description for the `PayloadKey`                                 |
| IndentLevel      | Integer | NO  | Set indentation level. Available values `1 - 5`                  |
| Title            | String  | NO  | Title for the `PayloadKey`. If empty, `PayloadKey` is used       |
| ValueKeys        | Dict    | YES | Dict with keys matching items in `AvailableValues` array         |
| ValueKeysShared  | Dict    | NO  | Dict with shared dicts useable in `ValueKeys`                    |