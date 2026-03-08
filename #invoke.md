## Description
The `#invoke` command simply invokes a function at [[Late Applying]] and swaps its return value with current member. That's it:)

## Syntax
**mem:** `{ "key": "#self#invoke:" }` its possible but you need to use [[Command Batching]] in order to have a function pointer at member level \
**key:** _no implmentation_
### Param(s)
There are no parameters, just a function that is going to be invoked.

## Example
### Before Apply
```JS
// Spider Create Event
some_function = function() {
    return "Hello World!";
}

// somewhere in gml code:
var init_struct = { // init struct 
    some_function_result: "#self#invoke:some_function"
}

var obj = instance_create(20, 20, "MyLayer", Spider, init_struct);
```
### After Late Apply
```JS
{ // <-- obj struct
    some_function_result: "Hello World!"
}
```

---

### Author’s Recommendation: next read [[#choose]]
