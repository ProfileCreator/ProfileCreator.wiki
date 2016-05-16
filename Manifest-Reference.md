# Value Keys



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