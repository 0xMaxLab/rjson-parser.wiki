## Description
The `$clone` command works like [[$copy]] command, except for the fact that it is a [[late apply command|Late Applying]].
### What's the usecase?
Right away the `$clone` command has some history, and was first implemented for our steam game [ENNEAD](https://www.coldrock.games/www/unannounced.php) due to some reference issues with runtime data, where more than one object shared data with the others and that's exactly why we implemented the command. 
The usecase is very specific in my opinion, but we keept it as generic as possible,
it is commonly used in the raptor [SKIN](https://github.com/coldrockgames/gml-raptor/wiki/UI-Skins) system,
since the SKIN system makes runtime data injection very needly.

For the sake of simplicity I will not use the SKIN system for the explanation, but keep in mind that this command is intended for generating runtime data by using a behavior of the SKIN system. (The following behavior also applies for the raptor `instance_create` function.)

### In fact the behavior appears when using a init struct:
```JS
var init = {
    some_struct: {},
    some_value: 80
}
var obj = instance_create(20, 20, "Layer", Spider, init);
```
Now if `instance_create` is called the reference of the init struct \
does not vanish, rather all members of the init struct are transferred/joined into the new object (struct). \
But no worries, I will take you by the hand for this one ;)
```JS
// Let us use some pseudo references.
var init = { // 0001
    some_struct: {}, // 0002
    some_value: 80 // no ref -> value type
}

var obj = instance_create(20, 20, "Layer", Spider, init); // 0003
// The struct of the object would now look something like this:
{ // 0003
    some_struct: {}, // 0002
    some_value: 80 // no ref -> value type
}
```
> [!NOTE]
> The root struct has of course a different address, \
> but members with reference types are still normally referenced.

### So far nothing special, right?
But exactly this behavior was our problem, since you **mostly not want** your runtime data referenced by every object that is going to be created, you rather want to give every object its own unique runtime data. In order to fix that, we made the `$clone` to clone the given struct at [[Late Applying]] and since all members (including the twin struct) get transferred into a new struct (new reference), there is no way that the cloned twin struct is going to be referenced by the init struct. (So in reality `$clone` overrides the reference by cloning and assigning it to the original member which has been previously transferred.)
> [!IMPORTANT]
> Keep in mind that this behavior is only happening when using the `$clone` command directly in the init struct, \
> since only the init struct (root struct) is getting swapped with the actual object. \
> Let me give you two examples, in order to make things clear.


## Syntax
**member:** _no implementation_ \
**key:** `{ "$clone:key": { ... } }`
### Param(s)
There are no parameters, just a struct that is going to be cloned. ([deep_copy](https://github.com/coldrockgames/gml-raptor/wiki/Little-Helpers))

## Example
### Before Apply
```JS
{ // <-- root
    "$clone:some_struct1": { // 0001
        "some_array": [ 0, 1, 2, 3 ], // 0002
        "some_string": "hi I am a string:)"
    },
    "some_struct2": { // 0003
        "$clone:sub_twin": {} // 0004
    }
}
```
### After Late Apply
> [!NOTE]
> Notice how the reference of `some_struct2` stays the same for the root struct, \
> but the reference of `sub_twin` changes for `some_struct2`.
```JS
{
    "some_struct1": {                         // 0005 <-- new struct reference
        "some_array": [ 0, 1, 2, 3 ],         // 0006 <-- new array reference
        "some_string": "hi I am a string:)"
    },
    "some_struct2": {                         // 0003 <-- same reference as before
        "sub_twin": {}                        // 0007 <-- new struct reference
    }
}
```

---

### Author’s Recommendation: next read [[$this]]