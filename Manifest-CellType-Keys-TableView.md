A TableView can represents a payload key containing any of the following value types:

 * Dictionary
 * Array of dictionaries
 * Array of any property list value type. 

#### Payload Keys

* [Single Payload CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#single-payload-celltype)
* AvailablePayloadValueTypes: [`Array`, `Dict`] *

#### Content Keys

| Key              | Type    | Req | Description                                                      | 
|:-----------------|:--------|:----|:-----------------------------------------------------------------|
| DefaultValues    | Array   | NO  | Defines an array of dicts that will be pre-populated in the TableView |
| Description      | String  | NO  | Description for the `PayloadKey`                                 |
| MaxRows          | Number  | NO  | Defines the maximum number of rows allowed                       |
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