## Description
The `#theme` command simply resolves a raptor [Theme Color](https://github.com/coldrockgames/gml-raptor/wiki/UI-Themes).
 
## Syntax
**member:** `{ "key": "#theme:<name>" }` \
**key:** _no implementation_
### Param(s)
**name:** Case sensitive name of the color constant you want to reference.

## Example
### Before Apply
```JS
{ // <-- root
    // in the above line the `#theme` command is going to reference the color named 'main'
    "ref_theme": "#theme:main"
}
```
### After Apply
```JS
{
    "ref_theme": _runtime color value_
}
```

---

### Author’s Recommendation: next read [[#scribble]]
