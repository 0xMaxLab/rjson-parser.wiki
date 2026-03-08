## Description
The `#rgb` command simply resolves a rgb color at runtime.
 
## Syntax
**member:** `{ "key": "#rgb:<r>, <g>, <b>" }` | `{ "key": "#rgb:<rr><gg><bb>" }`\
**key:** _no implementation_
### Param(s)
**(r)ed:** Red proportion 0-255 | hex \
**(g)reen:** Green proportion 0-255 | hex \
**(b)lue:** Blue proportion 0-255 | hex

## Example
### Before Apply
```JS
{ // <-- root
    // in the above line the `#rgb` command is going to create the rgb color red
    "color_red": "#rgb:255, 0, 0",
    "color_red_hex": "#rgb:FF0000"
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

### Author’s Recommendation: next read [[#bgr]]
