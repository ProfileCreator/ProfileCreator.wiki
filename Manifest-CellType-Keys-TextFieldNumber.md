| Key              | Type    | Req | Description                                                        |
|:-----------------|:--------|:----|:-------------------------------------------------------------------|
| DefaultValue     | *       | NO  | Number pre-populated in the text field                             |
| Description      | String  | NO  | Description for the `PayloadKey`                                   |
| MinValue         | *       | NO  | Minimum accepted value. If undefined, `0` is used.                 |
| MaxValue         | *       | NO  | Maximum accepted value. If undefined, `99999` is used.             |
| Unit             | String  | NO  | String to explain what unit (MB, kB, cm etc.) the value represents |
| Title            | String  | NO  | Title for the `PayloadKey`. If empty, `PayloadKey` is used         |

\* Value can be either Integer or Float.