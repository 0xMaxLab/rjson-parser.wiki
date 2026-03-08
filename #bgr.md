## Description
The `#bgr` command simply resolves a bgr color at runtime.
 
## Syntax
**member:** `{ "key": "#bgr:<b>, <g>, <r>" }` | `{ "key": "#bgr:<bb><gg><rr>" }` \
**key:** _no implementation_
### Param(s)
**(b)lue:** Blue proportion 0-255 | hex \
**(g)reen:** Green proportion 0-255 | hex \
**(r)ed:** Red proportion 0-255 | hex

## Example
### Before Apply
```JS
{ // <-- root
    // in the above line the `#bgr` command is going to create the bgr color red
    "color_red": "#bgr:0, 0, 255",
    "color_red_hex": "#bgr:0000FF"
}
```
### After Apply
```JS
{
    "color_red": _runtime color value_,
    "color_red_hex": _runtime color value_
}
```

---

### Author’s Recommendation: next read [[#hsv]]
