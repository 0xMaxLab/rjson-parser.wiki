## Description
The `#scribble` command simply resolves a [scribble color](https://www.jujuadams.com/Scribble/#/latest/).
 
## Syntax
**member:** `{ "key": "#scribble:<name>" }` \
**key:** _no implementation_
### Param(s)
**name:** Case sensitive name of the color constant you want to reference.

## Example
### Before Apply
```JS
{ // <-- root
    // in the above line the `#scribble` command is going to reference the color named 'title'
    "ref_scribble": "#scribble:title"
}
```
### After Apply
```JS
{
    "ref_scribble": _runtime color value_
}
```

---

### Author’s Recommendation: next read [[#color]]
