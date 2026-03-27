RichJSON is highly extensible, allowing you to create custom modules to handle game-specific logic and data transformations.

---

To create a module, instantiate the `RichJsonModule` class and define your commands.
## `addCommand(name, func, [ignores])`
Adds a standard command resolved during the initial JSON read.
## `addLateApply(name, func, [ignores])`
Adds a command resolved during the **Late Applying** phase (after the initial structure is built).

<!-- obsidian -->
<h2 data-heading="🧠 The Command Context">🧠 The Command Context</h2>
<p>All command functions now receive a single <code>RichJsonContext</code> object. 
This encapsulates the state of the parser at the moment the command is triggered.</p>
<p>All command functions receive the following parameters: <code>function(parser, context)</code></p>
<h4 data-heading="&#x60;RichJsonContext&#x60; Properties"><code>RichJsonContext</code> Properties</h4>

Property | Description
-- | --
root | The root object (e.g., the file or game object).
current | The object or array currently being resolved.
currentCommand | The name of the command currently being executed.
currentMember | The value (string/object) currently being processed.
currentAddress | The internal RichJSON address path string.
currentName | The key or index name of the current member.

## 📦 Lifecycle Management

Registering a module makes it available, but you must **Include** it to activate its commands.

- **`registerModule(module)`**: Stores the module in the registry.
- **`includeModule(name)`**: Activates the module's commands. Note: You **cannot** override built-in commands.
- **`excludeModule(name)`**: Deactivates the module's commands without removing it from the registry.
- **`unregisterModule(name)`**: Removes the module entirely. **Fails if the module is currently included.** 
- **`isModuleRegistered(name)`**: Checks if a module exists in the registry.

## 💡 Example Implementation

```JS
import * as RichJson from "@rjson/parser"
// 1. Define and Register
const myModule = new RichJsonModule("my_module")
    .addCommand("ilog", (parser, context) => {
         console.log(context.currentMember);
         return context.currentMember;
    })
    .addLateApply("wlog", (parser, context) => {
         console.warn(context.currentMember);
         return context.currentMember;
    });

RichJson.registerModule(myModule);

// 2. Activate
RichJson.includeModule("my_module");
```

---
### Author’s Recommendation: next read [[Keep Key Command]]