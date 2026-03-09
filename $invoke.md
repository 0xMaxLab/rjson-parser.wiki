## Description
The `$invoke` command simply invokes a function at [[Late Applying]] and swaps its return value with current member. That's it:)

## Syntax
**mem:** `{ "key": "$ref$invoke:" }` its possible but you need to use [[Command Batching]] in order to have a function pointer at member level \
**key:** _no implmentation_
### Param(s)
There are no parameters, just a function that is going to be invoked.

## Example
### Before Apply
```JS
{
	some_function: function() {
	    return "Hello World!";
	},
    some_function_result: "$ref$invoke:some_function",
}

```
### After Late Apply
```JS
{
	some_function: function() {
	    return "Hello World!";
	},
    some_function_result: "Hello World!"
}
```

---

### Author’s Recommendation: next read [[Create a Module]]
