## Description
The `$env` command functions similarly to a reference command, but instead of pointing to other files, it retrieves values from a central **Environment Registry** defined in your code. This is ideal for injecting dynamic constants, configuration settings, or system-wide objects into your data.

## 1. Registering Environment Variables

Before a variable can be used in JSON, it must be added to the environment. The registry ensures that your macros are unique and protected.
```JS
import * as RichJson from "@rjson/parser"

const systemConfig = {
    version: "1.0.4",
    api_endpoint: "https://api.example.com",
    features: {
        logging: true
    }
};

// Register a single environment variable
RichJson.addEnvironmentVariable("Config", systemConfig);

// Register multiple environment variables at once
RichJson.addEnvironmentVariables({
    "Config": systemConfig,
    "DEBUG_MODE": true
});
```
## Syntax
**member:** `{ "key": "$global:<path>" }` \
**key:** _no implementation_
### Param(s)
**path:** Define the path to a global variable like 'name_of_global_var', its also possible to reference members in the global variable (object) like 'my_global/some_member'.

## Example
### Before Apply
```JS
import {addEnvironmentVariable} from "@rjson/parser"

// Registered in your application code:
RichJson.addEnvironmentVariable("Settings", {
    "theme": "dark",
    "thresholds": [10, 50, 100],
    "metadata": {
        "author": "Admin"
    }
});

{
    "app_settings": "$env:Settings",
    "current_theme": "$env:Settings/theme",
    "primary_threshold": "$env:Settings/thresholds[0]"
}
```
### After Apply
```JS
{
    "app_settings": {
        "theme": "dark",
        "thresholds": [10, 50, 100],
        "metadata": {
            "author": "Admin"
        }
    },
    "current_theme": "dark",
    "primary_threshold": 10
}
```

---

### Author’s Recommendation: next read [[$file]]
