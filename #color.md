## Description
The `#color` command simply resolves a [GameMaker color constant](https://manual.gamemaker.io/lts/en/GameMaker_Language/GML_Reference/Drawing/Colour_And_Alpha/Colour_And_Alpha.htm) at runtime.
 
## Syntax
**member:** `{ "key": "#color:<name>" }` \
**key:** _no implementation_
### Param(s)
**name:** Case sensitiv name of the color consant you want to reference.

## Example
### Before Apply
```JS
{ // <-- root
    // in the above line the `#color` command is going to reference the color 'c_red'
    "ref_color_red": "#color:c_red"
}
```
### After Apply
```JS
{
    "ref_color_red": _runtime color value_
}
```

---

### Author’s Recommendation: next read [[#rgb]]
