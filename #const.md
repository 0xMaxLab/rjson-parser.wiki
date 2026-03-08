## Description
The `#const` command resolves a **GameMaker built-in constant** at runtime. \
For example: vk_left, mb_left, fa_left, ...
 
## Syntax
**member:** `{ "key": "#const:<name>" }` \
**key:** _no implementation_
### Param(s)
**name:** The case-sensitive name of the const you want to use.

## Example
### Before Apply
```JS
{ // <-- root
    // In the line below, the `#const` command will have to value of the const named 'vk_left'
    "ref_const": "#const:vk_left"
}
```
### After Apply
```JS
{
    "ref_const": _runtime const value_
}
```

---

### Author’s Recommendation: next read [[#enum]]
