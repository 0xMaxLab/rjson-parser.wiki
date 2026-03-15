## Description
The `$file` command reads a **JSON file** and assigns its contents to the given member.
> [!NOTE]
> The `$file` command can only be used with JSON files that have a **root object**. \
> JSON files with a root array are **not supported**.
 
## Syntax
**member:** `{ "key": "$file:<path>" }` \
**key:** _no implementation_
### Param(s)
**path:** Define the path to a JSON file like this 'my/path/to/file', the path must be absolute, starting from the 'datafiles' folder inside your project directory.

## Example
### Before Apply
```JS
{ // <-- root
    // In the line below, the `$file` command will read the JSON file named `default_skin`
    "ref_file": "$file:skins/default_skin"
}
```
### After Apply
```JS
{
    "ref_file": _content of the JSON file_
}
```
> [!IMPORTANT]
> If the given JSON file contains RichJSON commands, those will be resolved as well.
> Quite handy right? ;)

This command allows you to build a highly modular file structure without changing a single line of GML code! \
For example, you can have one master file that references multiple other data files.
And it gets even better when combined with the [[$folder]]
 command!

---

### Author’s Recommendation: next read [[$folder]]
