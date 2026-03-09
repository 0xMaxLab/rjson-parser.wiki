## Description
The `$folder` command reads **all JSON files from a given folder** and assigns them to the specified member. \
For further reference, see also the Raptor function `directory_read_data_tree` [here](https://github.com/coldrockgames/gml-raptor/wiki/File-Access-%28Sync-Async%29).
 
## Syntax
**member:** `{ "key": "$folder:<path>" }` \
**key:** _no implementation_
### Param(s)
**path:** Defines the path to a folder, e.g. my/path/to/folder.
The path must be absolute, starting from the datafiles folder inside your project directory.

## Example
### Before Apply
```JS
{ // <-- root
    // In the line below, the `$folder` command will read all JSON files from the folder named `skins`
    "ref_folder": "$folder:path/to/folder"
}
```
### After Apply
```JS
{
    "ref_folder": {
        "some_folder": _content of the folder_,
        "some_json_file0": _content of the JSON file_,
        "some_json_file1": _content of the JSON file_
    }
}
```

---

### Author’s Recommendation: next read [[$merge]]
