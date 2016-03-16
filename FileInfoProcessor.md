FileInfoProcessors are internal functions or external scripts that return information for a file that's imported in the [File]() manifest content dict `CellType`.

# Index

* [Available FileInfoProcessors]()
    * [FileInfoProcessorCertificate]()
    * [FileInfoProcessorFallback]()
    * [FileInfoProcessorFont]()

* [FileInfoProcessor Development]()
    * [FileInfoProcessor Input]()
    * [FileInfoProcessor Output]()
    * [FileInfoProcessor Example Output]()
    * [FileInfoProcessor Key Reference]()


# Available FileInfoProcessors

## FileInfoProcessorCertificate
## FileInfoProcessorFallback
## FileInfoProcessorFont

# FileInfoProcessor Development

## FileInfoProcessor Input

## FileInfoProcessor Output

## FileInfoProcessor Example Output

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Title</key>
    <string>Filename.Extension</string>

    <!-- Label and Description for line 1 -->
    <key>LabelTop</key>
    <string>Path:</string>
    <key>DescriptionTop</key>
    <string>/tmp/Filename.Extension</string>

    <!-- Label and Description for line 2 -->
    <key>LabelMiddle</key>
    <string>Type:</string>
    <key>DescriptionMiddle</key>
    <string>Image</string>

    <!-- Label and Description for line 3 -->
    <key>LabelBottom</key>
    <string>Size:</string>
    <key>DescriptionBottom</key>
    <string>483 KB</string>
</dict>
</plist>
```

## FileInfoProcessor Key Reference
The following keys are available in every FileInfoProcessor return dict:

| Key               | Type    | Req | Description                    |
|:------------------|:--------|:----|:-------------------------------|
| Title             | String  | NO  | Title |
| LabelTop          | String  | NO  | LabelTop |
| DescriptionTop    | String  | NO  | DescriptionTop |
| LabelMiddle       | String  | NO  | LabelMiddle |
| DescriptionMiddle | String  | NO  | DescriptionMiddle |
| LabelBottom       | String  | NO  | LabelBottom |
| DescriptionBottom | String  | NO  | DescriptionBottom |