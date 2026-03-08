## Description
The `#enum` command resolves a **GameMaker Enum** at runtime. These enums are definied in a static enum struct that can be extended by using the following two approaches:
### 1. Add Methodes
```JS
///@func rich_json_add_enums(_enums)
///@desc Adds enum values to the global enum struct.
function rich_json_add_enums(_enums) {

///@func rich_json_add_enum(_name, _value)
///@desc Adds an enum value to the global enum struct.
function rich_json_add_enum(_name, _value) {
```
### 2. Key Command
```JS
{
    "#enum:def_enum": {
         "state": {
               "idle": 0,
               "move": 1,
               "die": 2
         }
    }
}
```
 
## Syntax
**member:** `{ "key": "#enum:<name>.<const>" }` \
**key:**
```JS
{ 
   "#enum:key": {
      <enum_definition1>,
      <enum_definition2>,
      <enum_definition3>,
      ...
   }
}
```
### Param(s)
**name:** The case-sensitive name of the enum you want to use. \
**const:** The case-sensitive const of the enum you want to use. \
**enum_definition:** Define a enum like `"<name>": { <consts> }`.

## Example
### Before Apply
```JS
// somewhere in gml:
rich_json_add_enum("state", { idle: 0, move: 1, die: 2 });
// or if you want to define more than one enum:
rich_json_add_enums({ 
     state: { idle: 0, move: 1, die: 2 }
});

{ // <-- root
    "#enum:def_enum": {
         "state": {
               "idle": 0,
               "move": 1,
               "die": 2
         }
    },
    "ref_enum": "#enum:state.idle"
}
```
### After Apply
```JS
{
    "def_enum": {
         "state": {
               "idle": 0,
               "move": 1,
               "die": 2
         }
    },
    "ref_enum": 0
}
```

---

### Author’s Recommendation: next read [[#macro]]
