## Description
The `$clone` command works like [[$copy]] command, except for the fact that it is a [[late apply command|Late Applying]].
### What's the usecase?
Right away the `$clone` command has some history, and was first implemented for a company named [coldrock.games](https://www.coldrock.games/) due to some reference issues with runtime data, where more than one object shared data with the others which should not be the case.
The usecase is very specific, but we it is designed as generic as possible.

### In fact the behavior appears when using reference data types:
```JS
import {mergeIntoTarget} from "@rjson/parser"

let data = {
    some_data: {},
    some_value: 80
};
let target = {};
target = mergeIntoTarget(target, data);
```
Now if `mergeIntoTarget` is called the reference of the data object \
does not vanish, rather all values of the data object are transferred/merged into the target object. \
No worries, I will take you by the hand for this one ;)
```JS
import {mergeIntoTarget} from "@rjson/parser"

// Let us use some pseudo references.
var data = { // 0001
    some_data: {}, // 0002
    some_value: 80 // no ref -> value type
};

var target = {}; // 0003
target = mergeIntoTarget(target, data); 
 
// The object of the target would now look something like this:
{ // 0003
    some_data: {}, // 0002
    some_value: 80 // no ref -> value type
}
```
> [!NOTE]
> The root object has of course a different address, \
> but members with reference types are still normally referenced.

### So far nothing special, right?
But exactly this behavior was the problem, since you **sometimes do not want** your runtime data referenced by every object that is going to be created, you rather want to give every object its own unique runtime data. In order to fix that, you can use `$clone` to clone the given object at [[Late Applying]] and since all fields (including the object that is going to be cloned) are transferred into a new object (new reference), there is no way that the cloned object is going to be referenced by the data object. (So in reality `$clone` overrides the reference by cloning and assigning it to the field which has been previously transferred.)
> [!IMPORTANT]
> Keep in mind that this behavior is only happening when using the `$clone` command on the root level of the data object, \
> since only the data object (root object) is getting swapped with the actual object. \
> Let me give you two examples, in order to make things clear.


## Syntax
**member:** _no implementation_ \
**key:** `{ "$clone:key": { ... } }`
### Param(s)
There are no parameters, just a object that is going to be cloned.

## Example
### Before Apply
```JS
{ // <-- root
    "$clone:some_object1": { // 0001
        "some_array": [ 0, 1, 2, 3 ], // 0002
        "some_string": "hi I am a string:)"
    },
    "some_object2": { // 0003
        "$clone:sub_twin": {} // 0004
    }
}
```
### After Late Apply
> [!NOTE]
> Notice how the reference of `some_object2` stays the same for the root object, \
> but the reference of `sub_twin` changes for `some_object2`.
```JS
{
    "some_object1": {                         // 0005 <-- new object reference
        "some_array": [ 0, 1, 2, 3 ],         // 0006 <-- new array reference
        "some_string": "hi I am a string:)"
    },
    "some_object2": {                         // 0003 <-- same reference as before
        "sub_twin": {}                        // 0007 <-- new object reference
    }
}
```

---

### Author’s Recommendation: next read [[$this]]