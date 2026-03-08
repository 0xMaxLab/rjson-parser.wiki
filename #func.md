## Description
The `#func` command works similar to [[#asset]], but instead of referencing assets, it is used to **reference global functions**.
> [!IMPORTANT]
> Why not simply use the `#asset` command you may ask? \
> Because the `#asset` command does not verify whether the given reference is actually a **function**.

## Syntax
**member:** `{ "key": "#func:<name>" }` \
**key:** _no implementation_
### Param(s)
**name:** The case-sensitive name of the GML function to reference.

## Example
### Before Apply
```JS
// somewhere in gml code:
function do_something() { ... }

{ // <-- root
   // In the line below, the `#func` command will reference the global function `do_something`
    "ref_func": "#func:do_something"
}
```
### After Apply
```JS
{
    "ref_func": _function pointer_
}
```

---

### Author’s Recommendation: next read [[#copy]]
