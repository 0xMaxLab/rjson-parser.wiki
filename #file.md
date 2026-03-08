## Description
The `#file` command reads a **JSON file** and assigns its contents to the given member. \
For reference, see also the Raptor function `file_read_struct` [here](https://github.com/coldrockgames/gml-raptor/wiki/File-Access-%28Sync-Async%29).
> [!NOTE]
> The `#file` command can only be used with JSON files that have a **root struct**. \
> JSON files with a root array are **not supported**.
 
## Syntax
**member:** `{ "key": "#file:<path>" }` \
**key:** _no implementation_
### Param(s)
**path:** Define the path to a JSON file like this 'my/path/to/file', the path must be absolute, starting from the 'datafiles' folder inside your project directory.

## Example
### Before Apply
<img width="402" height="437" alt="image" src="https://github.com/user-attachments/assets/71893325-cd3e-48b2-979c-6e9fb86258d0" />

```JS
{ // <-- root
    // In the line below, the `#file` command will read the JSON file named `default_skin`
    "ref_file": "#file:skins/default_skin"
}
```
### After Apply
```JS
{
    "ref_file": _content of the JSON file_
}
```
> [!IMPORTANT]
> If the given JSON file contains RichJson commands, those will be resolved as well.
> Quite handy right? ;)

This command allows you to build a highly modular file structure without changing a single line of GML code! \
For example, you can have one master file that references multiple other data files.
And it gets even better when combined with the [#folder](https://github.com/coldrockgames/doc-rich-json/wiki/%23file/_edit#folder)
 command!

---

### Author’s Recommendation: next read [[#folder]]
