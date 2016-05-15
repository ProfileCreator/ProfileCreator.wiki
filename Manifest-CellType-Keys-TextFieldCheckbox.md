#### Payload Keys

* [Single Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#single-payload-celltype) or [Multiple Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#multiple-payload-celltype)

**Checkbox**  
    * PayloadKeySuffix: Checkbox  
    * AvailablePayloadValueTypesCheckbox: [`Boolean`]

**TextField**  
    * PayloadKeySuffix: TextField  
    * AvailablePayloadValueTypesTextField: [`String`]

#### Content Keys

| Key                       | Type    | Req | Description                                                |
|:--------------------------|:--------|:----|:-----------------------------------------------------------|
| DefaultValueCheckbox      | Boolean | NO  | Default state of the checkbox                              |
| DefaultValueTextField     | String  | NO  | String pre-populated in the text field                     |
| Description               | String  | NO  | Description for the `PayloadKey`                           |
| PlaceholderValueTextField | String  | NO  | String shown if nothing is entered in the text field       |
| Title                     | String  | NO  | Title for the `PayloadKey`. If empty, `PayloadKey` is used |