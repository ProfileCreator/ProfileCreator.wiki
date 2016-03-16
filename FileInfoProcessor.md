FileInfoProcessors are internal functions or external scripts that return information for a file that's imported in the [File]() manifest content dict `CellType`.

# Index

* [Available FileInfoProcessors]()
    * [FileInfoProcessorCertificate]()
    * [FileInfoProcessorFallback]()
    * [FileInfoProcessorFont]()

* [FileInfoProcessor Development]()
    * [FileInfoProcessor Input]()
    * [FileInfoProcessor Output]()
    * [FileInfoProcessor Key Reference]()

# Available FileInfoProcessors

## FileInfoProcessorCertificate
## FileInfoProcessorFallback
## FileInfoProcessorFont

# FileInfoProcessor Development

## FileInfoProcessor Input
## FileInfoProcessor Output
## FileInfoProcessor Key Reference
The following keys are available in every FileInfoProcessor return dict:

| Key               | Type    | Req | Description                    |
|:------------------|:--------|:----|:-------------------------------|
| Title             | String  | YES | Title |
| LabelTop          | String  | YES | LabelTop |
| DescriptionTop    | String  | YES | DescriptionTop |
| LabelMiddle       | String  | YES | LabelMiddle |
| DescriptionMiddle | String  | YES | DescriptionMiddle |
| LabelBottom       | String  | YES | LabelBottom |
| DescriptionBottom | String  | YES | DescriptionBottom |