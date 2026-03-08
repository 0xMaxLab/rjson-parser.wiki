## Description
The `#macro` command works very similiar to the #macro feature but instead of a text replacement, the value is going to be referenced. And is also extendable by using the following two approuches:
### 1. Add Methodes
```JS
///@func rich_json_add_macros(_macros)
///@desc Adds macros to the global macro struct.
function rich_json_add_macros(_macros) {

///@func rich_json_add_macro(_name, _value)
///@desc Adds a macro to the global macro struct.
function rich_json_add_macro(_name, _value) {
```
### 2. Key Command
```JS
{
    "#macro:def_macro": {
         "MY_MACRO": "HelloWorld!"
    }
}
```
 
## Syntax
**member:** `{ "key": "#macro:<name>" }` \
**key:**
```JS
{ 
   "#enum:key": {
      <macro_definition1>,
      <macro_definition2>,
      <macro_definition3>,
      ...
   }
}
```
### Param(s)
**name:** The case-sensitive name of the macro you want to reference. \
**macro_definition:** Define a macro like `"<macro_name>": <macro_value>`.

## Example
### Before Apply
```JS
{ // <-- root
    "#macro:def_macro": {
         "MY_MACRO": "HelloWorld!"
    }
    "ref_macro": "#macro:MY_MACRO"
}
```
### After Apply
```JS
{
    "def_macro": {
         "MY_MACRO": "HelloWorld!"
    }
    "ref_macro": "HelloWorld!"
}
```

---

### Author’s Recommendation: next read [[#file]]
