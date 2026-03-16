## Description
Late Applying is a two-phase resolution process in RichJSON. It allows certain commands to remain "dormant" during the initial load, only resolving when the final data structure is fully initialized or manually triggered.

## The Two Phases of Resolution

## 1. Normal Apply (Initial Load)

When a JSON file is first parsed, RichJSON resolves most standard expressions. However, specific commands are **temporarily disabled** to prevent premature evaluation.
- **Disabled by Default:** `$this`, `$clone`, `$invoke`.
- **Behavior:** These commands are treated as literal strings during this phase.

## 2. Late Apply (Resolution)

To process the remaining logic, the data object must be resolved again. This is useful for commands that depend on a specific context (like a target object's properties) that might not be available during the first read.

## Manual Resolution

Use the `parseRichJson` function to manually trigger the resolution of late-apply commands within a structure.
```JS
import * as RichJson from "@rjson/parser"

const data = {
    "hp": "$this$invoke:calculate_health_points"
};

// Resolves $this and $invoke
const resolvedData = RichJson.parse(data);
```

## Why Use Late Apply?

Late Applying is essential for **Modular Content Creation** and **Dynamic Dependencies**. It allows you to:

1. **Delay Logic:** Keep function calls (`$invoke`) or this-references (`$this`) dormant until the object is actually used in your application.
2. **Preprocessing:** Merge multiple JSON files first, and only resolve the internal references once the final combined object is ready.
3. **Randomization:** Defer choices (like `$choose`) so that every time an object is "applied," it generates a unique result from the same template.

## Example: Modular Merging

**base.json**

```JSON
{ "hp": "$this$invoke:get_base_hp" }
```

**extension.json**

```JSON
{ "name": "Entity", "status": "Health: {$ref:hp}" }
```

**After Normal Apply (Merged):**

```JSON
{ 
  "name": "Entity", 
  "hp": "$this$invoke:get_base_hp", 
  "status": "Health: {$ref:hp}" 
}
```

**After Late Apply:**

```JSON
{ 
  "name": "Entity", 
  "hp": 100, 
  "status": "Health: 100" 
}
```

---

### Author’s Recommendation: next read [[$clone]]
