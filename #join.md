## Description
The `#join` command combines the functionality of the [[#ref|#ref (reference)]] command and the raptor function [struct_join](https://github.com/coldrockgames/gml-raptor/wiki/Little-Helpers). \
It is used to **merge structs or arrays**.  
⚠️ Note: Arrays are joined differently compared to structs!

## Syntax
**mem:** `{ "key": "#join:<references>" }` \
**key:** _no implementation_
### Param(s)
**references:** Define which structs or arrays are going to be joined , e.g.: \
'path/to/struct1, path/to/struct2, ... path/to/structx'.

## Example
### Before Apply
```JS
{ // <-- root
    "first_struct": {
        "some_array": [ 0, 1, 2, 3 ],
        "some_string": "hi I am a string:)"
    },
    "second_struct": {
        "some_array": [ 4 ],
        "some_string": "Hello World!",
        "some_number": 404
    },
    // In the line below, the `#join` command will join the members `first_struct` and `second_struct`
    "join_first_second": "#join:first_struct, second_struct",
    "join_second_first": "#join:second_struct, first_struct",
    "join_some_arrays1": "#join:first_struct/some_array, second_struct/some_array",
    "join_some_arrays2": "#join:second_struct/some_array, first_struct/some_array"
}
```
### After Apply
> [!NOTE]
> When joining structs, the left-hand struct loses against the right-hand struct.\
> In other words: \
> left < right \
> `"#join:first_struct, second_struct"`\
> This means that if both structs contain the same key, the values of the right struct will overwrite those of the left.

```JS
{
    "first_struct": {
        "some_array": [ 0, 1, 2, 3 ],
        "some_string": "hi I am a string:)"
    },
    "second_struct": {
        "some_array": [ 4 ],
        "some_string": "Hello World!",
        "some_number": 404
    },

    "join_first_second": {                       // "#join:first_struct, second_struct"
        "some_array": [ 4 ],
        "some_string": "Hello World!",
        "some_number": 404
    },
    "join_second_first": {                       // "#join:second_struct, first_struct"
        "some_array": [ 0, 1, 2, 3 ],
        "some_string": "hi I am a string:)"
        "some_number": 404
    },

    "join_some_arrays1": [ 0, 1, 2, 3, 4 ],       // "#join:first_struct/some_array, second_struct/some_array"
    "join_some_arrays2": [ 4, 0, 1, 2, 3 ]        // "#join:second_struct/some_array, first_struct/some_array"
}
```

---

### Author’s Recommendation: next read [[#merge_folder]]
