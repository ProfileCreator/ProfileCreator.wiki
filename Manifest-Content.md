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