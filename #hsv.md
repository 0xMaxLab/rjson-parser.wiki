## Description
The `#hsv` command simply resolves a hsv color at runtime.
 
## Syntax
**member:** `{ "key": "#hsv:<hue>, <saturation>, <value>" }` \
**key:** _no implementation_
### Param(s)
**hue:** The hue of the colour 0-255 \
**saturation:** How saturated the colour is 0-255 \
**value:** How dark the colour is 0-255

## Example
### Before Apply
```JS
{ // <-- root
    // in the above line the `#hsv` command is going to create the hsv color red
    "color_red": "#hsv:0, 255, 255",
}
```
### After Apply
```JS
{
    "color_red": _runtime color value_,
}
```

---

### Author’s Recommendation: next read [[#scribble]]
