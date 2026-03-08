## Description
The `#choose` command simply chooses a random value of a comma separated list at [[Late Applying]] using the [gml choose function](https://manual.gamemaker.io/lts/en/GameMaker_Language/GML_Reference/Maths_And_Numbers/Number_Functions/choose.htm).

## Syntax
**mem:** `{ "key": "#choose:<comma_separated_list>" }` \
**key:** _no implmentation_
### Param(s)
**comma_separated_list:**  Defines a comma separated list like 'some,random,values,10,20'.

## Example
### Before Apply
```JS
{
    "randome_value1": "#choose:10,20,30,40,50",
    "randome_value2": "#choose:10,20,30,40,50",
    "randome_value3": "#choose:10,20,30,40,50"
}
```
### After Late Apply
```JS
{
    // "#choose:10,20,30,40,50"
    "randome_value1": 20,
    "randome_value2": 40,
    "randome_value3": 10
}
```

---

### Author’s Recommendation: next read [[Create a Module]]
