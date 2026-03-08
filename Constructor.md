## Description
By now you can define your game data in JSON files modular, but something is still missing, right? \
As a game developer, you absolutely want to have **data classes** in your game logic.  
Wouldn't it be great if you could use them **directly in JSON**? 

That's exactly what **Constructors** are for.
There are two types of constructors you need to understand:

**1. Normal Constructor** \
Called instantly when RichJSON is resolved (e.g. via `file_read_struct` or `rich_json_apply`)

**2. Late Apply Constructor** \
Called later during [[Late Applying]].

## Syntax
**mem:** _no implementation_ \
**key (normal):** `{ "key=<class_name>": { ... } }` \
**key (late):** `{ "key==<class_name>": { ... } }`
### Param(s)
**class_name:** The name of the class that will be constructed.
> [!IMPORTANT]
> Constructor parameters cannot be used.

## Example
### Before Apply
```JS
function DataClass() : constructor {
     name = undefined;
     hp = 40;
}

{
    "some_struct=DataClass": {
         "name": "Hawkmax"
    }
}
```
### After Apply
```JS
{
    "some_struct": {
         "name": "Hawkmax",
         "hp": 40
    }
}
```

### What is the difference between normal and late apply constructors?
Both are `new <class_name>` calls. The difference is in the gml-code of your classes. Some classes might require data to be available in other objects when they get constructed. Imagine some Monster class to be constructed but to calculate the `max_hp` value of that monster, the constructor needs information about the current level, where the Monster shall spawn.

In normal apply the constructor would be called when the file is read. This could be the loading screen or even before the intro scene runs.\
As a late apply constructor (`==`) the constructor would only be called when `instance_create` happens on the Monster object. And then, the current level and other data is available.

---

### Author’s Recommendation: next read [[Inheritance]]
