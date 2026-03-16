## Description
**Command batching** was implemented to allow combining multiple commands into a single expression.  
Although this feature is very specific and not often used in practice, it still has valid use cases.  
In particular, it provides opportunities for **RichJSON modules**.

## Syntax
**member:** `{ "key": "$first$second$third:<params>" }` \
**key:** `"$first$second$third:key": { ... }`
> [!NOTE]
> The commands are executed in order, each using the result of the previous command (if available)

## Example
### Before Applyment
```JS
import * as RichJson from "@rjson/parser"

function do_something() {
    return "Hello World!";
}
RichJson.addEnvironmentVariable("do_something", do_something);

{
    "text": "$env$invoke:do_something"
}
```
### After Applyment
```JS
{
    "text": "Hello World!"
}
```

---

### Author’s Recommendation: next read [[Command Piping]]