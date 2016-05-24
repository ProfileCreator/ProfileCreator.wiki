The payload keys are used to define a key-value pair that is available in the profile payload.  
These keys help the application turn the manifest into a valid profile.

#### Single Payload CellType

A [CellType](https://github.com/ProfileCreator/ProfileCreator/wiki/Manifest-Reference#celltype-keys) that only include _one_ possible payload key-value have to use the following keys to define the payload:

| Key              | Type    | Req  | Description |
|:-----------------|:--------|:-----|:------------|
| Optional         | Boolean | NO   | If `YES`, excludes payload from profile if value is empty |
| PayloadKey       | String  | YES  | Key for payload in profile |
| PayloadKeyPath   | String  | NO*  | Hierarchy this key is at the end of |
| PayloadScope     | String  | NO   | What scope this payload key is allowed in |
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