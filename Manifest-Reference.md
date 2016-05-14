This is a reference for each possible key in a ProfileCreator manifest.

# Description

A manifest is a property list file that contains payload key/value pairs for one or more payloads.

The manifest also require keys that describe how the payload settings should be presented to and edited by the user. It may also include restrictions, descriptions, default values etc.

It can be described as the blueprint for the final profile payload.

_No user settings are saved in the manifest, these are stored in the profile configuration file._

# Index

* [Manifest Root](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#manifest-root)
    * [Root Keys](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#root-keys)
    * [Root Keys Example](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#root-keys-example)

* [Manifest Content](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#manifest-content)
    * [Manifest Content Dictionary Types](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#manifest-content-dictionary-types)
        * [Selection](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#selection)
        * [Payload](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#payload)
        * [Payload Value](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#payload-value)
    * [Manifest Content Keys](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#manifest-content-keys)
        * [General Keys](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#general-keys)
        * [Payload Keys](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#payload-keys)
            * [Single Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#single-payload-celltype)
            * [Multiple Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#multiple-payload-celltype)
        * [CellType Keys](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#celltype-keys)
            * [TableViewColumns](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#tableviewcolumns)
            * [TableViewColumn General Keys](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#tableviewcolumn-general-keys)
            * [TableViewColumn CellType Keys](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#tableviewcolumn-celltype-keys)
            * [TableViewColumn Example](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#tableviewcolumn-example)
        * [Value Keys](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#value-keys)
        * [Value Keys Example](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#value-keys-example)
    * [Manifest Content Example](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#manifest-content-example)
* [Availability](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#availability)
    * [Availability Keys](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#availability-keys)
        * [Availability Key Descriptions](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#availability-key-descriptions)
        * [Availability Examples](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#availability-examples)

* [Runtime Keys](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#runtime-keys-developer) (Developer)
* [Manifest Linter](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#manifest-linter)

# Manifest Root
The manifest is defined at the root level of the property list by setting a `Title` and a (unique) `Domain` to uniquely identify the manifest. 

It also requires a `ManifestContent` array to describe what payload types and keys are available to include in a profile.

## Root Keys
The following keys are available in the root of the manifest:

| Key                   | Type    | Req | Description                    |
|:----------------------|:--------|:----|:-------------------------------|
| AllowMultiplePayloads | Boolean | NO  | If adding multiple payloads is supported |
| Availability          | Array   | NO  | See [Availability](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#availability) |
| CellType              | String  | YES | The only supported value is `Menu` |
| Domain                | String  | YES | A globally unique reverse-DNS style identifier that identifies the manifest|
| IconName              | String  | NO  | Name of an image included in the application bundle to use as icon |
| IconPath              | String  | NO  | Local path to an image to use as icon |
| IconPathBundle        | String  | NO  | Local path to a bundle with an icon to copy and use as icon |
| ManifestContent       | Array   | YES | Array of manifest content dictionaries |
| PayloadTabTitle       | String  | NO* | *Required if `AllowMultiplePayloads` is set to `YES`. Holds the `Identifier` of a [Manifest Content Dict](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#manifest-content) whose value will be set as title.
| PayloadScope          | Array   | NO  | _Ignored for profiles targeting iOS_. Supported values are: `System` or `User`. Determines the scopes this payload is supported in. Defaults to `User` if key wasn't found or empty.
| PayloadType           | String  | YES | The PayloadType for the payload. If the payload can have multiple PayloadTypes, this has to define the `Identifier` of the GUI element whose value or processor determines which payload type is used. |
| PayloadTypes          | Array   | NO* | *Required if multiple PayloadTypes are available, else ignored.
| Title                 | String  | YES | Title shown in the payload library |

## Root Keys Example

This is the manifest root for the [Calendar](https://github.com/ProfileCreator/ProfileCreator/blob/master/ProfileCreator/Supporting%20Files/ProfileManifests/Apple/com.apple.caldav.account.plist) manifest:

``` xml
<key>CellType</key>
<string>Menu</string>
<key>Domain</key>
<string>com.apple.caldav.account</string>
<key>Title</key>
<string>Calendar</string>
<key>IconName</key>
<string>MenuIconCalendar.png</string>
<key>IconPathBundle</key>
<string>/Applications/Calendar.app</string>
<key>AllowMultiplePayloads</key>
<true/>
<key>PayloadTypes</key>
<array>
	<string>com.apple.caldav.account</string>
</array>
<key>PayloadTabTitle</key>
<string>CC84A191-01D5-4E45-8419-84FCCD456C6D</string>
<key>ManifestContent</key>
    <array>
        ...
    </array>
```
# Manifest Content

The `ManifestContent` key holds an array of dictionaries describing what each row in the manifest view of the profile editor should contain. 

## Manifest Content Dictionary Types

There are three types of content dictionaries available:

##### Selection

The selection dictionary type _may_ contain nested dictionaries (sub-keys) that become available depending on the selection in the UI. The following `CellType` values have the possibility to provide nested keys:

<pre>
Any CellType whose name contain: <b>Checkbox</b>, <b>PopUpButton</b> or <b>SegmentedControl</b>
</pre>

The `Checkbox` and `PopUpButton` types can also simultaneously conform to the [payload]() dictinary type.

##### Payload

The payload type define one or more payload keys and also describe how the payload value input should be presented to the user.

##### Payload Value

The payload value type is only available in selection type manifest dictionaries. It's only allowed in the `ValueKeys` array when the selection itself defines a `PayloadKey` and it's state determine the value of that key.

The payload value content dictionary may only contain one key-value pair:

| Key                | Type    | Req | Description                                                |
|:-------------------|:--------|:----|:-----------------------------------------------------------|
| PayloadValue       | *       | YES | The value used in the profile when parent item is selected |

## Manifest Content Keys

### General Keys

The following keys are available to all `ManifestContent` dictionaries: 

| Key                | Type   | Req | Description |
|:-------------------|:-------|:----|:------------|
| Availability       | Array  | NO  | See [Availability](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#availability) |
| Identifier         | String | YES | A globally unique identifier within the manifest. Using a UUID is suggested. |
| CellType           | String | YES | See [CellType Keys](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#celltype-keys) for available cell types and keys |
| ToolTipDescription | String | NO  | Additional description of the manifest content dictionary |

Depending on the value of `CellType`, additional keys and requirement become available. Please see that specific [CellType Key](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#celltype-keys) for more information.

### Payload Keys

The payload keys are used to define a key-value pair that is available in the profile payload.  
These keys help the application turn the manifest into a valid profile.

#### Single Payload CellType

A [CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#celltype-keys) that only include _one_ possible payload key-value have to use the following keys to define the payload:

| Key              | Type    | Req  | Description |
|:-----------------|:--------|:-----|:------------|
| Optional         | Boolean | NO   | If `YES`, excludes payload from profile if value is empty |
| PayloadKey       | String  | YES  | Key for payload in profile |
| PayloadKeyPath   | String  | NO*  | Hierarchy this key is at the end of |
| PayloadType      | String  | YES  | What payload type this key is a member of |
| PayloadValueType | String  | NO** | Determines what xml value type the payload value should be saved as in the profile |
| Required         | Boolean | NO   | If `YES`, cannot be excluded and requires a (correct) value |
| SupervisedOnly   | Boolean | NO   | If `YES`, marks payload to only be available to [supervised]() devices |

\*Required if `PayloadKey` is not at the root of the profile `PayloadContent`  
\**Required if [CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#celltype-keys) _AvailablePayloadValueTypes_ has more than one option (else ignored).

#### Multiple Payload CellType

Any [CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#celltype-keys) with the possiblility to define multiple payload keys and values may choose:

* Use the [single payload](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#single-payload-celltype) key-value approach.

**OR** 

* Define a payload key and value for each possible entry. 

**_It's not possible to mix single- and multiple payload keys in a manifest content dictionary._**

#### Multiple Payload Keys Variations

The multiple payload keys are equal to the single payload keys except they are tied to a single UI element in the cell type.

Theser are all available key variations:

| Optional          | PayloadKey          | PayloadKeyPath          | PayloadType          | PayloadValueType          | Required          |
|:------------------|:--------------------|:------------------------|:---------------------|:--------------------------|:------------------|
| OptionalCheckbox  | PayloadKeyCheckbox  | PayloadKeyPathCheckbox  | PayloadTypeCheckbox  | PayloadValueTypeCheckbox  | RequiredCheckbox  |
| OptionalHost      | PayloadKeyHost      | PayloadKeyPathHost      | PayloadTypeHost      | PayloadValueTypeHost      | RequiredHost      |
| OptionalPort      | PayloadKeyPort      | PayloadKeyPathPort      | PayloadTypePort      | PayloadValueTypePort      | RequiredPort      |
| OptionalTextField | PayloadKeyTextField | PayloadKeyPathTextField | PayloadTypeTextField | PayloadValueTypeTextField | RequiredTextField |

### CellType Keys
Depending on what `CellType` is chosen for a manifest content dictionary, new keys become available and required within that manifest content dictionary. 

Below is a list of all available cell types and their additional content keys.

* [Checkbox](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#checkbox)
* [CheckboxNoDescription](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#checkboxnodescription)
* [DatePicker](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#datepicker)
* [DatePickerNoTitle](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#datepickernotitle)
* [File](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#file)
* [PopUpButton](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#popupbutton)
* [PopUpButtonLeft](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#popupbuttonleft)
* [PopUpButtonNoTitle](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#popupbuttonnotitle)
* [SegmentedControl](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#segmentedcontrol)
* [TableView](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#tableview)
    * [TableViewColumns](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#tableviewcolumns)
    * [TableViewColumn General Keys](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#tableviewcolumn-general-keys)
    * [TableViewColumn CellType Keys](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#tableviewcolumn-celltype-keys)
    * [TableViewColumn Example](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#tableviewcolumn-example)
* [TextField](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#textfield)
* [TextFieldCheckbox](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#textfieldcheckbox)
* [TextFieldDaysHoursNoTitle](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#textfielddayshoursnotitle)
* [TextFieldHostPort](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#textfieldhostport)
* [TextFieldHostPortCheckbox](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#textfieldhostportcheckbox)
* [TextFieldNoTitle](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#textfieldnotitle)
* [TextFieldNumber](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#textfieldnumber)
* [TextFieldNumberLeft](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#textfieldnumberleft)
* [TextView](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#textview)

---
#### Checkbox  

Payload Keys:

* [Single Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#single-payload-celltype)
* AvailablePayloadValueTypes: [`Boolean`]

Content Keys:

| Key              | Type    | Req | Description                                                      | 
|:-----------------|:--------|:----|:-----------------------------------------------------------------|
| DefaultValue     | Boolean | NO  | String pre-populated in the text field                           |
| Description      | String  | NO  | Description for the `PayloadKey`                                 |
| IndentLevel      | Integer | NO  | Set indentation level. Available values `1 - 5`                  |
| IndentLeft       | Boolean | NO  | If `YES`, indents entire text field to match `CellType` "Left"   |
| Title            | String  | NO  | Title for the `PayloadKey`. If empty, `PayloadKey` is used       |
| ValueKeys        | Dict    | NO  | Dict with all keys matching available values*                    |

\* For any checkbox, the only available keys are `True` and `False`. See [Value Keys](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#value-keys) for more info.

---
#### CheckboxNoDescription

Payload Keys:

* [Single Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#single-payload-celltype)
* AvailablePayloadValueTypes: [`Boolean`]

Content Keys:

| Key              | Type    | Req | Description                                                      | 
|:-----------------|:--------|:----|:-----------------------------------------------------------------|
| DefaultValue     | Boolean | NO  | String pre-populated in the text field                           |
| FontWeight       | String  | NO  | Bold                                                             |
| IndentLevel      | Integer | NO  | Set indentation level. Available values `1 - 5`                  |
| IndentLeft       | Boolean | NO  | If `YES`, indents entire text field to match `CellType` "Left"   |
| Title            | String  | NO  | Title for the `PayloadKey`. If empty, `PayloadKey` is used       |
| ValueKeys        | Dict    | NO  | Dict with all keys matching available values*                    |

\* For any checkbox, the only available keys are `True` and `False`. See [Value Keys](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#value-keys) for more info.

---
#### DatePicker

Payload Keys:

* [Single Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#single-payload-celltype)
* AvailablePayloadValueTypes: [`Date`]

Content Keys:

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

---
#### DatePickerNoTitle

Payload Keys:

* [Single Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#single-payload-celltype)
* AvailablePayloadValueTypes: [`Date`]

Content Keys:

| Key                   | Type    | Req | Description                                                      | 
|:----------------------|:--------|:----|:-----------------------------------------------------------------|
| DefaultValue          | Date    | NO  | Date pre-populated in the date picker                            |
| IndentLevel           | Integer | NO  | Set indentation level. Available values `1 - 5`                  |
| IndentLeft            | Boolean | NO  | If `YES`, indents entire text field to match `CellType` "Left"   |
| MinValueOffsetDays    | Integer | NO  | Set earliest date selectable by offset from `now` in days. Can be combined with other offsets |
| MinValueOffsetHours   | Integer | NO  | Set earliest date selectable by offset from `now` in hours. Can be combined with other offsets |
| MinValueOffsetMinutes | Integer | NO  | Set earliest date selectable by offset from `now` in minutes. Can be combined with other offsets |
| ShowDateInterval      | Boolean | NO  | If `YES`, shows date interval between now and selection in text  |
| ShowDateTime          | Boolean | NO  | If `YES`, shows and allows editing of the hour, minute and seconds |

---
#### File

Payload Keys:

* [Single Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#single-payload-celltype)
* AvailablePayloadValueTypes: [`Data`]

Content Keys:

| Key                   | Type    | Req | Description                                                      | 
|:----------------------|:--------|:----|:-----------------------------------------------------------------|
| AllowedFileTypes      | Array   | NO  | Array of UTIs that requires selected file to conform to any of the selected UTIs |
| AllowedFileExtensions | Array   | NO  | Array of file extensions that is required of the selected file   |
| ButtonTitle           | String  | NO  | Title for the button to add file. Defaults to `Add File...`      |
| Description           | String  | NO  | Description for the `PayloadKey`                                 |
| FileInfoProcessor     | String  | NO  | Name of the [File Info Processor](https://github.com/ProfileCreator/ProfileCreator/wiki/FileInfoProcessors) to use to retrieve file info |
| FilePrompt            | String  | NO  | Prompt shown when no file is selected. Defaults to `Add File...` |
| Title                 | String  | NO  | Title for the `PayloadKey`. If empty, `PayloadKey` is used       |

---
#### PopUpButton

Payload Keys:

* [Single Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#single-payload-celltype) or [Multiple Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#multiple-payload-celltype)
* AvailablePayloadValueTypes: [`Boolean`, `String`]

Content Keys:

| Key              | Type    | Req | Description                                                      | 
|:-----------------|:--------|:----|:-----------------------------------------------------------------|
| AvailableValues  | Array   | YES | Array of titles (strings) for the items in the pop up button     |
| DefaultValue     | String  | NO  | Title from `AvailableValues` that should be selected by default  |
| Description      | String  | NO  | Description for the `PayloadKey`                                 |
| IndentLevel      | Integer | NO  | Set indentation level. Available values `1 - 5`                  |
| Title            | String  | NO  | Title for the `PayloadKey`. If empty, `PayloadKey` is used       |
| ValueKeys        | Dict    | YES | Dict with keys matching items in `AvailableValues` array         |
| ValueKeysShared  | Dict    | NO  | Dict with shared dicts useable in `ValueKeys`                    |

---
#### PopUpButtonLeft

Payload Keys:

* [Single Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#single-payload-celltype) or [Multiple Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#multiple-payload-celltype)
* AvailablePayloadValueTypes: [`Boolean`, `String`]

Content Keys:

| Key              | Type    | Req | Description                                                      | 
|:-----------------|:--------|:----|:-----------------------------------------------------------------|
| AvailableValues  | Array   | YES | Array of titles (strings) for the items in the pop up button     |
| DefaultValue     | String  | NO  | Title from `AvailableValues` that should be selected by default  |
| Description      | String  | NO  | Description for the `PayloadKey`                                 |
| Title            | String  | NO  | Title for the `PayloadKey`. If empty, `PayloadKey` is used       |
| ValueKeys        | Dict    | YES | Dict with keys matching items in `AvailableValues` array         |
| ValueKeysShared  | Dict    | NO  | Dict with shared dicts useable in `ValueKeys`                    |

---
#### PopUpButtonNoTitle

Payload Keys:

* [Single Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#single-payload-celltype) or [Multiple Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#multiple-payload-celltype)
* AvailablePayloadValueTypes: [`Boolean`, `String`]

Content Keys:

| Key              | Type    | Req | Description                                                      | 
|:-----------------|:--------|:----|:-----------------------------------------------------------------|
| AvailableValues  | Array   | YES | Array of titles (strings) for the items in the pop up button     |
| DefaultValue     | String  | NO  | Title from `AvailableValues` that should be selected by default  |
| Description      | String  | NO  | Description for the `PayloadKey`                                 |
| IndentLevel      | Integer | NO  | Set indentation level. Available values `1 - 5`                  |
| ValueKeys        | Dict    | YES | Dict with keys matching items in `AvailableValues` array         |
| ValueKeysShared  | Dict    | NO  | Dict with shared dicts useable in `ValueKeys`                    |

---
#### SegmentedControl

Payload Keys:

_No Payload information can be used with this cell type._

Content Keys:

| Key              | Type    | Req | Description                                                      | 
|:-----------------|:--------|:----|:-----------------------------------------------------------------|
| AvailableValues  | Array   | YES | Array of titles (strings) for the items in the segmented control |
| ValueKeys        | Dict    | YES | Dict with keys matching items in `AvailableValues` array         |
| ValueKeysShared  | Dict    | NO  | Dict with shared dicts useable in `ValueKeys`                    |

---
#### TableView

A TableView can either represents a payload key containing an array of dictionaries or just an array of any other property list type or a payload key containing a dictionary. 

Payload Keys:

* [Single Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#single-payload-celltype)
* AvailablePayloadValueTypes: [`Array`, `Dict`] *

Content Keys:

| Key              | Type    | Req | Description                                                      | 
|:-----------------|:--------|:----|:-----------------------------------------------------------------|
| Description      | String  | NO  | Description for the `PayloadKey`                                 |
| TableViewColumns | Array   | YES | Array of table view column dictionaries. See [TableViewColumn Keys](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#tableviewcolumn-keys) |
| Title            | String  | NO  | Title for the `PayloadKey`. If empty, `PayloadKey` is used       |

\* If `Dict` is set as the [PayloadValueType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#single-payload-celltype), the only supported table view column count is two (2). When using `Dict`, one of the table view column dictionaries is required to define the boolean key `DictKey`.

#### TableViewColumns

The table view colums and it's values are defined in a column dictionary which resembles the manifest content dictionaries.

##### TableViewColumn General Keys

All [Payload Keys](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#payload-keys) are available in a `TableViewColumns` dictionary.

The following keys are also available to all `TableViewColumns` dictionaries:

| Key              | Type    | Req   | Description                                                      |
|:-----------------|:--------|:------|:-----------------------------------------------------------------|
| CellType         | String  | YES   | See [TableViewColumn CellType Keys](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#tableviewcolumn-celltype-keys) for available cell types and keys |
| ColumnWidth      | Float   | NO  | Set a static column width. |
| DictKey          | Boolean | NO\** | Only supported value is: `True` |
| Identifier       | String  | YES   | A globally unique identifier within the manifest content dict. Using a UUID is suggested. |
| Title            | String  | YES\* | Title of the table view column                                   |


\* If only one table view column dictionary is defined, `Title` is not required and the table view header will be hidden.  
\** If `PayloadValueType` is set to `Dict`, this key is Required.

Depending on the value of `CellType`, additional keys and requirement become available. Please see that specific [TableViewColumn CellType Key](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#tableviewcolumn-celltype-keys) for more information

##### TableViewColumn CellType Keys

Depending on what `CellType` is chosen for a table view column dictionary, new keys become available and required within that manifest content dictionary.

Below is a list of all available table view cell types and their additional content keys.

* [TableViewCheckbox](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#tableviewcheckbox)
* [TableViewPopUpButton](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#tableviewpopupbutton)
* [TableViewTextField](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#tableviewtextfield)
* [TableViewTextFieldNumber](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#tableviewtextfieldnumber)

##### TableViewCheckbox

| Key              | Type    | Req | Description                                                      | 
|:-----------------|:--------|:----|:-----------------------------------------------------------------|
| DefaultValue     | Boolean | NO  |                                                                  |

##### TableViewPopUpButton

| Key              | Type    | Req | Description                                                      | 
|:-----------------|:--------|:----|:-----------------------------------------------------------------|
| AvailableValues  | Array   | YES | Array of titles (strings) for the items in the pop up button     |
| ValueKeys        | Dict    | YES | Dict with keys matching items in `AvailableValues` array         |
| ValueKeysShared  | Dict    | NO  | Dict with shared dicts useable in `ValueKeys`                    |

##### TableViewTextField

| Key              | Type    | Req | Description                                                      | 
|:-----------------|:--------|:----|:-----------------------------------------------------------------|
| DefaultValue     | String  | NO  | String pre-populated in the text field                           |
| PlaceholderValue | String  | NO  | String shown if nothing is entered in the text field. Defaults to column title |

##### TableViewTextFieldNumber

| Key              | Type    | Req | Description                                                      | 
|:-----------------|:--------|:----|:-----------------------------------------------------------------|
| DefaultValue     | String  | NO  | String pre-populated in the text field                           |
| PlaceholderValue | String  | NO  | String shown if nothing is entered in the text field. Defaults to column title |

#### TableViewColumn Example

This is the table view column array for the [AirPlay](https://github.com/ProfileCreator/ProfileCreator/blob/master/ProfileCreator/Supporting%20Files/ProfileManifests/Apple/com.apple.airplay.plist) manifest:

```xml
<key>TableViewColumns</key>
    <array>
    
        <!-- First Column -->
        <dict>
            <key>Identifier</key>
            <string>2E8D9BBF-D019-4C61-AEE5-7DFC1019CBAE</string>
            <key>Availability</key>
            <array>
                <dict>
                    <key>AvailabilityKey</key>
                    <string>Self</string>
                    <key>AvailabilityOS</key>
                    <string>OSX</string>
                    <key>Available</key>
                    <false/>
                </dict>
            </array>
            <key>Title</key>
            <string>Device Name (iOS)</string>
            <key>PlaceholderValue</key>
            <string>Device Name</string>
            <key>PayloadType</key>
            <string>com.apple.airplay</string>
            <key>PayloadKey</key>
            <string>DeviceName</string>
            <key>PayloadValueType</key>
            <string>String</string>
            <key>CellType</key>
            <string>TableViewTextField</string>
        </dict>
        
        <!-- Second Column -->
        <dict>
            <key>Identifier</key>
            <string>50F0206D-ABA6-4AC2-A521-50F893A2160A</string>
            <key>Availability</key>
            <array>
                <dict>
                    <key>AvailabilityKey</key>
                    <string>Self</string>
                    <key>AvailabilityOS</key>
                    <string>iOS</string>
                    <key>Available</key>
                    <false/>
                </dict>
            </array>
            <key>Title</key>
            <string>DeviceID (OS X)</string>
            <key>PayloadType</key>
            <string>com.apple.airplay</string>
            <key>PayloadKey</key>
            <string>DeviceID</string>
            <key>PayloadValueType</key>
            <string>String</string>
            <key>CellType</key>
            <string>TableViewTextField</string>
        </dict>
        
        <!-- Third Column -->
        <dict>
            <key>Identifier</key>
            <string>FA0003DC-A282-4013-A8F2-6D2B293DF46E</string>
            <key>Title</key>
            <string>Password</string>
            <key>PayloadType</key>
            <string>com.apple.airplay</string>
            <key>PayloadKey</key>
            <string>Password</string>
            <key>PayloadValueType</key>
            <string>String</string>
            <key>CellType</key>
            <string>TableViewTextField</string>
        </dict>
    </array>
```

---
#### TextField

Payload Keys:

* [Single Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#single-payload-celltype)
* AvailablePayloadValueTypes: [`String`]

Content Keys:

| Key              | Type    | Req | Description                                                |
|:-----------------|:--------|:----|:-----------------------------------------------------------|
| DefaultValue     | String  | NO  | String pre-populated in the text field                     |
| Description      | String  | NO  | Description for the `PayloadKey`                           |
| PlaceholderValue | String  | NO  | String shown if nothing is entered in the text field       |
| Title            | String  | NO  | Title for the `PayloadKey`. If empty, `PayloadKey` is used |

---
#### TextFieldCheckbox

Payload Keys:

* [Single Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#single-payload-celltype) or [Multiple Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#multiple-payload-celltype)

**Checkbox**  
    * PayloadKeySuffix: Checkbox  
    * AvailablePayloadValueTypesCheckbox: [`Boolean`]

**TextField**  
    * PayloadKeySuffix: TextField  
    * AvailablePayloadValueTypesTextField: [`String`]

Content Keys:

| Key                       | Type    | Req | Description                                                |
|:--------------------------|:--------|:----|:-----------------------------------------------------------|
| DefaultValueCheckbox      | Boolean | NO  | Default state of the checkbox                              |
| DefaultValueTextField     | String  | NO  | String pre-populated in the text field                     |
| Description               | String  | NO  | Description for the `PayloadKey`                           |
| PlaceholderValueTextField | String  | NO  | String shown if nothing is entered in the text field       |
| Title                     | String  | NO  | Title for the `PayloadKey`. If empty, `PayloadKey` is used |

#### TextFieldDaysHoursNoTitle

This `CellKey` is very niched and is used in the general settings for selecting profile removal.

Use of this key should be very rare.

_No additional keys_

#### TextFieldHostPort

| Key                  | Type    | Req | Description                                                |
|:---------------------|:--------|:----|:-----------------------------------------------------------|
| DefaultValueHost     | String  | NO  | String pre-populated in the host text field                |
| DefaultValuePort     | String  | YES | String pre-populated in the port text field                |
| Description          | String  | NO  | Description for the `PayloadKey`                           |
| OptionalHost         | String  | NO  | |
| OptionalPort         | String  | NO  | |
| PayloadKeyHost       | String  | NO  | |
| PayloadKeyPort       | String  | NO  | |
| PayloadParentKeyHost | String  | NO  | |
| PayloadParentKeyPort | String  | NO  | |
| PlaceholderValueHost | String  | NO  | String shown if nothing is entered in the host text field  |
| PlaceholderValuePort | String  | NO  | String shown if nothing is entered in the port text field  |
| RequiredHost         | Boolean | NO  | If set, overrides `Enabled` and `Required` and requires a (correct) value |
| RequiredPort         | Boolean | NO  | If set, overrides `Enabled` and `Required` and requires a (correct) value |
| Title                | String  | NO  | Title for the `PayloadKey`. If empty, `PayloadKey` is used |

#### TextFieldHostPortCheckbox

| Key                  | Type    | Req | Description                                                |
|:---------------------|:--------|:----|:-----------------------------------------------------------|
| DefaultValueCheckbox | Boolean | NO  | Default state of the checkbox                              |
| DefaultValueHost     | String  | NO  | String pre-populated in the host text field                |
| DefaultValuePort     | String  | YES | String pre-populated in the port text field                |
| Description          | String  | NO  | Description for the `PayloadKey`                           |
| PlaceholderValueHost | String  | NO  | String shown if nothing is entered in the host text field  |
| PlaceholderValuePort | String  | NO  | String shown if nothing is entered in the port text field  |
| RequiredHost         | Boolean | NO  | If set, overrides `Enabled` and `Required` and requires a (correct) value |
| RequiredPort         | Boolean | NO  | If set, overrides `Enabled` and `Required` and requires a (correct) value |
| Title                | String  | NO  | Title for the `PayloadKey`. If empty, `PayloadKey` is used |

#### TextFieldNoTitle

Key `PayloadValueType`: *Ignored* ( defaults to `String` )

| Key              | Type    | Req | Description                                                |
|:-----------------|:--------|:----|:-----------------------------------------------------------|
| DefaultValue     | String  | NO  | String pre-populated in the text field                     |
| Description      | String  | NO  | Description for the `PayloadKey`                           |
| IndentLevel      | Integer | NO  | Set indentation level. Available values `1 - 5`                  |
| PlaceholderValue | String  | NO  | String shown if nothing is entered in the text field       |

#### TextFieldNumber

| Key              | Type    | Req | Description                                                        |
|:-----------------|:--------|:----|:-------------------------------------------------------------------|
| DefaultValue     | *       | NO  | Number pre-populated in the text field                             |
| Description      | String  | NO  | Description for the `PayloadKey`                                   |
| MinValue         | *       | NO  | Minimum accepted value. If undefined, `0` is used.                 |
| MaxValue         | *       | NO  | Maximum accepted value. If undefined, `99999` is used.             |
| Unit             | String  | NO  | String to explain what unit (MB, kB, cm etc.) the value represents |
| Title            | String  | NO  | Title for the `PayloadKey`. If empty, `PayloadKey` is used         |

\* Value can be either Integer or Float.

#### TextFieldNumberLeft

| Key              | Type    | Req | Description                                                        |
|:-----------------|:--------|:----|:-------------------------------------------------------------------|
| DefaultValue     | *       | NO  | Number pre-populated in the text field                             |
| Description      | String  | NO  | Description for the `PayloadKey`                                   |
| MinValue         | *       | NO  | Minimum accepted value. If undefined, `0` is used.                 |
| MaxValue         | *       | NO  | Maximum accepted value. If undefined, `99999` is used.             |
| Title            | String  | NO  | Title for the `PayloadKey`. If empty, `PayloadKey` is used         |

\* Value can be either Integer or Float.

#### TextView

Key `PayloadValueType`: *Ignored* ( defaults to `String` )

| Key              | Type    | Req | Description                                                |
|:-----------------|:--------|:----|:-----------------------------------------------------------|
| DefaultValue     | String  | NO  | String pre-populated in the text field                     |
| Description      | String  | NO  | Description for the `PayloadKey`                           |
| PlaceholderValue | String  | NO  | String shown if nothing is entered in the text field       |
| Title            | String  | NO  | Title for the `PayloadKey`. If empty, `PayloadKey` is used |

## Manifest Content Example

This is the manifest content array for the [Calendar](https://github.com/ProfileCreator/ProfileCreator/blob/master/ProfileCreator/Supporting%20Files/ProfileManifests/Apple/com.apple.caldav.account.plist) manifest:

``` xml
<key>ManifestContent</key>
	<array>
		<dict>
			<key>Identifier</key>
			<string>D91E7B0F-2EA0-46C6-B04C-30E443B967A4</string>
			<key>Title</key>
			<string>Account Description</string>
			<key>Optional</key>
			<true/>
			<key>PayloadType</key>
			<string>com.apple.caldav.account</string>
			<key>PayloadKey</key>
			<string>CalDAVAccountDescription</string>
			<key>Description</key>
			<string>The display name of the account</string>
			<key>CellType</key>
			<string>Menu</string>
			<key>ToolTipDescription</key>
			<string>The description of the account</string>
		</dict>
		<dict>
			<key>Availability</key>
			<array>
				<dict>
					<key>AvailabilityKey</key>
					<string>RequiredHost</string>
					<key>AvailabilityOS</key>
					<string>OSX</string>
					<key>AvailabilityValue</key>
					<true/>
				</dict>
			</array>
			<key>Identifier</key>
			<string>D5551825-A8FB-455B-8C16-EFA22E7E728E</string>
			<key>Title</key>
			<string>Account Hostname and Port</string>
			<key>PayloadType</key>
			<string>com.apple.caldav.account</string>
			<key>PayloadKeyHost</key>
			<string>CalDAVHostName</string>
			<key>PayloadKeyPort</key>
			<string>CalDAVPort</string>
			<key>DefaultValuePort</key>
			<string>8443</string>
			<key>Description</key>
			<string>The CalDAV hostname or IP address and port number</string>
			<key>CellType</key>
			<string>TextFieldHostPort</string>
			<key>ToolTipDescription</key>
			<string>The server address and port on which to connect to the server</string>
		</dict>
		<dict>
			<key>Identifier</key>
			<string>6901F6A5-955D-4339-B225-CD1F05634FDD</string>
			<key>Title</key>
			<string>Principal URL</string>
			<key>Optional</key>
			<true/>
			<key>PayloadType</key>
			<string>com.apple.caldav.account</string>
			<key>PayloadKey</key>
			<string>CalDAVPrincipalURL</string>
			<key>Description</key>
			<string>The Principal URL for the CalDAV account</string>
			<key>CellType</key>
			<string>TextField</string>
			<key>ToolTipDescription</key>
			<string>The base URL to the user’s calendar. In OS X this URL is required if the user doesn’t provide a password, because auto-discovery of the service will fail and the account won’t be created</string>
		</dict>
		<dict>
			<key>Availability</key>
			<array>
				<dict>
					<key>AvailabilityKey</key>
					<string>Required</string>
					<key>AvailabilityOS</key>
					<string>OSX</string>
					<key>AvailabilityValue</key>
					<true/>
				</dict>
			</array>
			<key>Identifier</key>
			<string>CC84A191-01D5-4E45-8419-84FCCD456C6D</string>
			<key>Title</key>
			<string>Account Username</string>
			<key>Required</key>
			<true/>
			<key>PayloadType</key>
			<string>com.apple.caldav.account</string>
			<key>PayloadKey</key>
			<string>CalDAVUsername</string>
			<key>PayloadValueType</key>
			<string>String</string>
			<key>Description</key>
			<string>The CalDAV username</string>
			<key>CellType</key>
			<string>TextField</string>
			<key>ToolTipDescription</key>
			<string>The user&apos;s login name</string>
		</dict>
		<dict>
			<key>Identifier</key>
			<string>2D557087-9D64-4BAE-B010-F53A20CC939D</string>
			<key>Title</key>
			<string>Account Password</string>
			<key>Optional</key>
			<true/>
			<key>PayloadType</key>
			<string>com.apple.caldav.account</string>
			<key>PayloadKey</key>
			<string>CalDAVPassword</string>
			<key>Description</key>
			<string>The CalDAV password</string>
			<key>CellType</key>
			<string>TextField</string>
			<key>ToolTipDescription</key>
			<string>The user&apos;s password</string>
		</dict>
		<dict>
			<key>Availability</key>
			<array>
				<dict>
					<key>AvailabilityKey</key>
					<string>Optional</string>
					<key>AvailabilityOS</key>
					<string>OSX</string>
					<key>AvailabilityValue</key>
					<true/>
				</dict>
			</array>
			<key>Identifier</key>
			<string>BBC4CA69-6A61-42FD-88EF-18867C97C18B</string>
			<key>Title</key>
			<string>Use SSL</string>
			<key>PayloadType</key>
			<string>com.apple.caldav.account</string>
			<key>PayloadKey</key>
			<string>CalDAVUseSSL</string>
			<key>PayloadValueType</key>
			<string>Boolean</string>
			<key>DefaultValue</key>
			<true/>
			<key>Description</key>
			<string>Enable Secure Socket Layer communication with CalDAV server</string>
			<key>CellType</key>
			<string>Checkbox</string>
			<key>ToolTipDescription</key>
			<string>Whether or not to use SSL</string>
		</dict>
	</array>
```

# Value Keys

The `ValueKeys` key is used in the [selection](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#selection) type manifest dictionary (whose name contain: `Checkbox`, `PopUpButton` or `SegmentedControl`).

It holds the sub-keys that will be shown depending on the current selection in the UI.

### Value Keys Structure

`ValueKeys` is a dictionary that should contain one key for each of the available strings in the `AvailableValues` array.

(For `Checkbox` dictionaries, there is no 'AvailableValues' key present. The only available keys in the `ValueKeys` dictionary is `True` and `False` corresponding to the checkbox button's state).

### Value Keys Example

This is the `ValueKeys` dict in the `EmailAccountType` content dict from the [Email](https://github.com/ProfileCreator/ProfileCreator/blob/master/ProfileCreator/Supporting%20Files/ProfileManifests/Apple/com.apple.mail.managed.plist) manifest

It's a PopUpButton with two available selections: `POP` and `IMAP`

``` xml
<key>ValueKeys</key>
<dict>
    <key>POP</key>
    <array>
        <dict>
            <key>PayloadValue</key>
            <string>EmailTypePOP</string>
        </dict>
    </array>
    <key>IMAP</key>
    <array>
        <dict>
            <key>PayloadValue</key>
            <string>EmailTypeIMAP</string>
        </dict>
        <dict>
            <key>Identifier</key>
            <string>C85C6D52-CDB8-4A02-AC72-FD6070E636A4</string>
            <key>Optional</key>
            <true/>
            <key>PayloadType</key>
            <string>com.apple.mail.managed</string>
            <key>PayloadKey</key>
            <string>IncomingMailServerIMAPPathPrefix</string>
            <key>Description</key>
            <string>Path Prefix</string>
            <key>CellType</key>
            <string>TextFieldNoTitle</string>
            <key>ToolTipDescription</key>
            <string>CHANGEME</string>
        </dict>
    </array>
</dict>
```

## Value Keys Shared

The `ValueKeysShared` is a dictionary of manifest content dictionaries that can be referenced by multiple selections in the `ValueKeys` dictionary.

The most common use case is when multiple options use the same sub-key(s).

### Value Keys Shared Structure

The `ValueKeysShared` dictionary is populated by one or more manifest content dictionaries and the key used is optional but needs to be unique.

The key used for a dictionary inside `ValueKeysShared` can be referenced inside a 

### Value Keys Shared Example

This is part of the `ValueKeys` and `ValueKeysShared` dicts in the `IncomingMailServerAuthentication` content dict from the [Email](https://github.com/ProfileCreator/ProfileCreator/blob/master/ProfileCreator/Supporting%20Files/ProfileManifests/Apple/com.apple.mail.managed.plist) manifest

It's a PopUpButton with multiple selections, but only: `None`, `Password` and `MD5 Challenge-Response` is included below.

``` xml
<key>ValueKeys</key>
<dict>
    <key>None</key>
    <array>
        <dict>
            <key>PayloadValue</key>
            <string>EmailAuthNone</string>
        </dict>
    </array>
    <key>Password</key>
    <array>
        <dict>
            <key>PayloadValue</key>
            <string>EmailAuthPassword</string>
        </dict>
        
        <!-- This dict defines that the shared manifest content dict 'Password' should be inserted here -->
        <dict>
            <key>SharedKey</key>
            <string>Password</string>
        </dict>
    </array>
    <key>MD5 Challenge-Response</key>
    <array>
        <dict>
            <key>PayloadValue</key>
            <string>EmailAuthCRAMMD5</string>
        </dict>
        
        <!-- This dict defines that the shared manifest content dict 'Password' should be inserted here -->
        <dict>
            <key>SharedKey</key>
            <string>Password</string>
        </dict>
    </array>
    ...
</dict>
<key>ValueKeysShared</key>
<dict>
    <key>Password</key>
    <dict>
        <key>Identifier</key>
        <string>4C899047-9418-4B96-ACBE-4A562D27BD40</string>
        <key>Title</key>
        <string>Password</string>
        <key>PayloadType</key>
        <string>com.apple.mail.managed</string>
        <key>PayloadKey</key>
        <string>IncomingPassword</string>
        <key>Description</key>
        <string>The password for the incoming mail server</string>
        <key>CellType</key>
        <string>TextField</string>
        <key>ToolTipDescription</key>
        <string>Password for the Incoming Mail Server</string>
    </dict>
</dict>
```

# Availability

`Availability` is a special key that may be used in any dictionary inside the manifest. Each dictionary in the array describes additional information, or an "override" to the manifest key and value it's targeting.

The `Availability` array has to be added to the same dictionary as the key it's overriding.

This is used to handle the multiple cases where a payload behaves differently on iOS and OS X, and where payloads or keys were introduced in a specific OS Version.

Best practice is to _disable_ keys and manifests and leave the manifest content dict setting available to everyone. The opposite would be to make the manifest content dict settings as restrictive as possible and then use the availability dict to enable for the os and version it applies to.

## Availability Keys

The following keys are available to all availability dictionaries:

| Key                | Type    | Req | Description |
|:-------------------|:--------|:----|:------------|
| [AvailabilityKey](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#availabilitykey) | String | YES | Sets what key or type this availability dict targets |
| [AvailabilityOS](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#availabilityos) | String | YES | Sets what Operating System this availability dict targets |
| [AvailabilityValue](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#availabilityvalue) | * | NO | Overrides the value of the key set in the `AvailabilityKey`|
| [Available](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#available) | String | NO | Sets if the target of this availability dict is available or not for the selected `AvailabilityOS` |
| [AvailableFrom](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#availablefrom) | String | NO | Version number of `AvailabilityOS` from which the availability dict applies. Default: `0` |
| [AvailableTo](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#availableto) | String | NO | Version number of `AvailabilityOS` to which the availability dict applies. Default: `999` |
| [AvailableIf](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#availableif) | Dict | NO | Adds conditions to when the `AvailabilityValue` should be applied. |

## Availability Key Descriptions

The `Availability` key holds an array of availability dicts and is available to any dict in the manifest. 

It's used to tell the application if the selected key has any special cases that need to handled. Most commonly used to determine which payload keys are available to an OS type, and from and to what OS Version they are useable in.

### AvailabilityKey

This set which key the availability dict targets.

If you want to set the availability of the `Required` key inside a [Manifest Content Dict](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#manifest-content-dictionary-types) you set `Required` as the value of the `AvailabilityKey`.

In the manifest root, `Self` may be used to refer to the entire manifest.

### AvailabilityOS

This key set what OS this availability dict handles. Supported values are:

* `Any` (Special cases, normally either iOS or OSX is set as the `AvailabilityOS`.)
* `iOS`
* `OSX`

### AvailabilityValue

This key acts as an override and will set the value of the `AvailabilityKey` to the defined value.

Common use case is if a payload key is required in one OS and not in the other.

### Available

Sets if the target of this availability dict is available or not for the selected `AvailabilityOS`

Only used when a key or manifest isn't available in one or more operating systems.

### AvailableFrom

This sets a starting version for the selected `AvailabilityOS` from which the `AvailabilityKey` is available. 

If no `AvailableFrom` key is set, it defaults to `0`.

### AvailableTo

This sets an ending version for the selected `AvailabilityOS` to which the `AvailabilityKey` is available. 

If no `AvailableTo` key is set, it defaults to `Latest Version (999)`.

### AvailableIf

This adds conditions other than os to when the AvailabilityValue will be applied.

This is a `Dict` that can contain the following keys:

#### Selection

The Selection keys adds a condition where if the value of the selection manifest content dict (set in the `SelectionIdentifier` is equal to the `SelectionValue`, then the `AvailableIf` returns true and the `AvailabilityValue` is replaced.

| Key                 | Type    | Req | Description |
|:--------------------|:--------|:----|:------------|
| [SelectionIdentifier](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#selectionidentifier) | String  | YES | Identifier for the selection type manifest content dict that should be queried |
| [SelectionValue](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#selectionvalue)      | *       | YES | The value which activates the availability dict |

#### SelectionIdentifier

...

#### SelectionValue

...

## Availability Examples

#### Override the value of a manifest key for a specific OS Version.

If for example a `PayloadKey` is `Required` in OS X, but not in iOS you remove the `Required` key from that `PayloadKey`'s [Manifest Content Dict](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#manifest-content-dictionary-types) and add an availability dict that looks like this:

``` xml
<key>Availability</key>
<array>
	<dict>
		<!-- What key should be modified -->
		<key>AvailabilityKey</key>
		<string>Required</string>
		
		<!-- What os the modification targets -->
		<key>AvailabilityOS</key>
		<string>OSX</string>

		<!-- The new value for the key set in AvailabilityKey under the targeted os -->
		<key>AvailabilityValue</key>
		<true/>
	</dict>
</array>
```

#### Disable a PayloadKey or manifest for a specific OS.
If an entire manifest or a key inside the manifest isn't available in all operating systems, then the ones that doesn't support it have to be disabled using an availability dict that looks like this:

``` xml
<key>Availability</key>
<array>
	<dict>
		<!-- What key should be modified -->
		<key>AvailabilityKey</key>
		<string>Self</string>
		
		<!-- What os the modification targets -->
		<key>AvailabilityOS</key>
		<string>OSX</string>

		<!-- Set 'Available' to false to disable the 'AvailabilityKey' target for the targeted os -->
		<key>Available</key>
		<false/>
	</dict>
</array>
```

#### Change the value of a key depending on the selection in another cell view.

If a selection in aother cell view should determine the value of a key in the current cell view, then you need to add an availability dict in the manifest content dict where the value changes:

``` xml
<key>Availability</key>
<array>
	<dict>
		<!-- What key should be modified -->
		<key>AvailabilityKey</key>
		<string>PayloadType</string>
		
		<!-- What os the modification targets -->
		<key>AvailabilityOS</key>
		<string>OSX</string>

		<!-- Set 'Available' to false to disable the 'AvailabilityKey' target for the targeted os -->
		<key>AvailabilityValue</key>
		<string></string>

		<!-- The condition when this value replacement should happen -->
		<key>AvailableIf</key>
		<dict>

			<!-- The identifier of the selection cell view that determines the value -->
			<key>SelectionIdentifier</key>
			<string></string>

			<!-- The value in the selection cell view that activates the value override -->
			<key></key>
			<string></string>
		</dict>
	</dict>
</array>
```

# Runtime Keys (Developer)

The following keys might be added to the manifest in memory by the application to keep track of certain internal states. 

**These keys will never be saved, and will be overwritten if found in a manifest file.**

| Key              | Type    | Description                                                        | 
|:-----------------|:--------|:-------------------------------------------------------------------|
| Path             | String  | Local path to the source file                                      |
| ProfileEditor    | *       | Pointer to a currently open ProfileEditor window                   |
| ProfileExporter  | *       | Pointer to a currently open ProfileExport window                   |

# Manifest Linter

There is a built-in linter inside the ProfileCreator application that can scan all manifests and display a detailed report for manifests that haven't been configured correctly or are missing suggested or recommended settings.

Read more about manifest linting here:

* [Manifest Linting](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Linting)