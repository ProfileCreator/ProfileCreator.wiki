#### Payload Keys

_No Payload information can be used with this cell type._

#### Content Keys

| Key              | Type    | Req | Description                                                      | 
|:-----------------|:--------|:----|:-----------------------------------------------------------------|
| AvailableValues  | Array   | YES | Array of titles (strings) for the items in the segmented control |
| ValueKeys        | Dict    | YES | Dict with keys matching items in `AvailableValues` array         |
| ValueKeysShared  | Dict    | NO  | Dict with shared dicts useable in `ValueKeys`                    |