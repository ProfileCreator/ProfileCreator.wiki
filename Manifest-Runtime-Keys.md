The following keys might be added to the manifest in memory by the application to keep track of certain internal states. 

**These keys will never be saved, and will be overwritten if found in a manifest file.**

| Key              | Type    | Description                                                        | 
|:-----------------|:--------|:-------------------------------------------------------------------|
| Path             | String  | Local path to the source file                                      |
| ProfileEditor    | *       | Pointer to a currently open ProfileEditor window instance          |
| ProfileExporter  | *       | Pointer to a currently open ProfileExport window instance          |