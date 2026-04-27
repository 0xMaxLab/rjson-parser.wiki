## updateConfiguration(config)
Updates the library's behavior by merging a new configuration object into the global state.

| **Property**                | **Type**  | **Default** | **Description**                                                         |
| --------------------------- | --------- | ----------- | ----------------------------------------------------------------------- |
| `infoEnabled`               | `boolean` | `true`      | Enables logging for basic start and stop infos.                         |
| `debugEnabled`              | `boolean` | `false`     | Enables detailed logging for debugging JSON transformations.            |
| `fileCacheEnabled`          | `boolean` | `true`      | Toggles the internal file system caching mechanism.                     |
| `lateConstructorEnabled`    | `boolean` | `true`      | Delays object construction, read more about [[Late Applying]].          |
|`stringInterpolationsEnabled`| `boolean` | `true`      | Toggles if string interpolations should be resolved.                    |
| `crashOnNestedCloneEnabled` | `boolean` | `true`      | Throws an error if a clone operation is triggered within another clone. |
## Usage Example
```
import * as RichJson from "@rjson/parser"

// Enable debug mode and disable caching
RichJson.updateConfiguration({
    debugEnabled: true,
    fileCacheEnabled: false
});
```
### Author’s Recommendation: next read [[FileHelper]]