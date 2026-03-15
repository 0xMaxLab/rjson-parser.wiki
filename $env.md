## Description
The `$global` command acts very similar to the [[$ref|$ref (reference)]] command, despite the fact that it is used to reference global variables.

## Syntax
**member:** `{ "key": "$global:<path>" }` \
**key:** _no implementation_
### Param(s)
**path:** Define the path to a global variable like 'name_of_global_var', its also possible to reference members in the global variable (object) like 'my_global/some_member'.

## Example
### Before Apply
```JS
// somewhere in gml code:
global.some_global = {
    "some_array": [ [ 0, 1 ], {}, "Hello World!" ],
    "some_object": {
         "some_member": false
    }
};

{ // <-- root
    // in the above line the `$global` command is going to reference the global variable `some_global`
    "ref_global": "$global:some_global",
    "ref_array": "$global:some_global/some_array",
    "ref_object": "$global:some_global/some_object"
}
```
### After Apply
```JS
{
	"ref_global": {                                          // "$global:some_global"
         "some_array": [ [ 0, 1 ], {}, "Hello World!" ],
         "some_object": {
              "some_member": false
         }
    },
    "ref_array": [ [ 0, 1 ], {}, "Hello World!" ],           // "$global:some_global/some_array"
    "ref_object": {                                          // "$global:some_global/some_object"
         "some_member": false
    }
}
```

---

### Author’s Recommendation: next read [[$file]]
