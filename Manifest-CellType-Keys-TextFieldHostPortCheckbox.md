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