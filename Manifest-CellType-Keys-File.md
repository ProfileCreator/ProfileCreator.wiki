#### Payload Keys

* [Single Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#single-payload-celltype)
* AvailablePayloadValueTypes: [`Data`]

#### Content Keys

| Key                   | Type    | Req | Description                                                      | 
|:----------------------|:--------|:----|:-----------------------------------------------------------------|
| AllowedFileTypes      | Array   | NO  | Array of UTIs that requires selected file to conform to any of the selected UTIs |
| AllowedFileExtensions | Array   | NO  | Array of file extensions that is required of the selected file   |
| ButtonTitle           | String  | NO  | Title for the button to add file. Defaults to `Add File...`      |
| Description           | String  | NO  | Description for the `PayloadKey`                                 |
| FileInfoProcessor     | String  | NO  | Name of the [File Info Processor](https://github.com/ProfileCreator/ProfileCreator/wiki/FileInfoProcessors) to use to retrieve file info |
| FilePrompt            | String  | NO  | Prompt shown when no file is selected. Defaults to `Add File...` |
| Title                 | String  | NO  | Title for the `PayloadKey`. If empty, `PayloadKey` is used       |