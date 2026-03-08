## Description
The `#copy` command combines the functionality of [[#ref|#ref (reference)]] and the raptor function [deep_copy](https://github.com/coldrockgames/gml-raptor/wiki/Little-Helpers). \
It is used to **recursively clone structs or arrays**.

## Syntax
**member:** `{ "key": "#copy:<path>" }` \
**key:** _no implementation_
### Param(s)
**path:** Define the path to a member, e.g. 'my/path/to/member'.  
The specified member (including all its children) will be cloned.

## Example
### Before Apply
```JS
{ // <-- root
    "some_struct": {
        "some_array": [ 0, 1, 2, 3 ],
        "some_string": "hi I am a string:)"
    },
    // In the line below, the `#copy` command will deep copy the member `some_struct` and all of its children
    "copy_struct": "#copy:some_struct"
}
```
### After Apply
```JS
{
    "some_struct": {
        "some_array": [ 0, 1, 2, 3 ],
        "some_string": "hi I am a string:)"
    },

    "copy_struct": {                          // <-- new struct reference (copy_struct != some_struct)
        "some_array": [ 0, 1, 2, 3 ],         // <-- new array reference (copy_struct.some_array != some_struct.some_array)
        "some_string": "hi I am a string:)"
    },
}
```

---

### Author’s Recommendation: next read [[Command Batching]]
