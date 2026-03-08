## Description
The `#find` command uses the gml `with` statement, in order to find the specified game object.

## Syntax
**mem:** _no implementation_ \
**key:** `{ "#find:key": { "find_type": "#asset:<find_type>", "skin_flavor": "<flavor_wildcard>" } }`
### Param(s)
**find_type:** Type of game object that should be found. \
**flavor_wildcard (optional):** Flavor wildcard string that the found object should have.

## Example
### Before Apply
```JS
var obj = instance_create(20, 20, "MyLayer", Spider, { skin_flavor: "Normal.Sand" });

{
     "#find:found_obj": { "find_type": "#asset:Spider", "skin_flavor": "Normal" }
}
```
### After Late Apply
```JS
{
     "found_obj": _obj ref id_ // found_obj == obj --> true
}
```

---

### Author’s Recommendation: next read [[#spawn]]