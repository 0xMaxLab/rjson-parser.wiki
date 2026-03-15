## Description
The `$this` command uses the same behavior like [[$clone]], \
but instead of cloning the given object, it can be used to reference members at [[Late Applying]]. \
For example, when the root object becomes the object that is going to be created, it's then possible to reference members of this object. \
If this sounds confusing to you, please check out the [[$clone]] command first, where this behavior get's explained in depth.

## Syntax
**mem:** `{ "key": "$this:<path>" }` \
**key:** _no implementation_
### Param(s)
**path:** Define the path to a member like this 'my/path/to/member'.

## Example
### Before Apply
```JS
var init_object = { // init object 
    ref_sprite_index: "$this:sprite_index",
    ref_image_alpha: "$this:image_alpha",
    ref_some_function: "$this:some_function"
}

var obj = instance_create(20, 20, "MyLayer", Spider, init_object);
```
### After Late Apply
> [!IMPORTANT]
> Notice how `$this` acts as the current root, in this case, it is going to be the object, since it's a late apply command. \
> `$this` != this --> `$this` == root object
```JS
{ // <-- obj object
    ref_sprite_index: _sprite id of obj_,
    ref_image_alpha: 1,
    ref_some_function: function() { // function pointer of 'some_function'
         ilog("Hello World!");
    }
}

// the following conditions are true:
obj.ref_sprite_index == obj.sprite_index
obj.ref_image_alpha == obj.image_alpha
obj.ref_some_function == obj.some_function
```

---

### Author’s Recommendation: next read [[$invoke]]
