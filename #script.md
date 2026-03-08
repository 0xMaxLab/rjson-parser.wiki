## Description
The `#script` command simply binds a function that is going to call a [scriptor script](https://github.com/coldrockgames/doc-scriptor/wiki).

## Syntax
**mem:** `{ "key": "#script:<path>" }` \
**key:** _no implementation_
### Param(s)
**path:** Defines the path (without extension) of the script that should be called by the function.

## Example
### Before Apply
```JS
// some_script.scriptor located in 'datafiles/scripts/sub' folder
var text = args[0]
ilog(text)


// somewhere in gml code
var script_struct = {
     some_script: "#script:sub/some_script"
};

script_struct = rich_json_apply(script_struct)
```
### After Late Apply
```JS
script_struct.some_script("Hello World!");

// console log would be:
345: I Hello World!
```

---

### Author’s Recommendation: next read [[#find]]