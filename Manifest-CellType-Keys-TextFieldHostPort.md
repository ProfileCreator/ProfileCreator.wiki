#### Payload Keys

...

#### Content Keys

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