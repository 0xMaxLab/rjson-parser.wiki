## File and Directory Loading

RichJSON allows you to treat your entire file system as a structured data source. You can load individual files or entire directory trees, which are then automatically parsed and resolved into a single object.

## File System Structure
Imagine you have a project folder named `data/` with the following contents:
```
data/
├── config.json
├── profiles/
│   ├── admin.json
│   └── guest.json
└── metadata.json
```

## Loading a Single File `readRichJsonFile`
Using `readRichJsonFile`, you target a specific path. The system reads the JSON, processes any internal RichJSON commands (like `$env` or class constructors), and returns the object.
```JS
// Loading metadata.json
const metadata = readRichJsonFile("./data/metadata.json");

console.log(metadata); 
// Output: { "version": "1.0.2", "author": "RichJsonSystem" }
```

## Loading a Directory (Recursive) `readRichJsonDirectory`
Using `readRichJsonDirectory`, the system maps the entire folder hierarchy. Filenames (minus extensions) become keys, and sub-folders become nested objects.
```JS
const projectData = readRichJsonDirectory("./data");

console.log(projectData);
```
**Resulting Object Structure:** The physical directory is flattened into this logical nested object:
```JSON
{
  "config": {
    "api_url": "https://api.example.com",
    "retries": 3
  },
  "profiles": {
    "admin": {
      "role": "superuser",
      "permissions": ["all"]
    },
    "guest": {
      "role": "visitor",
      "permissions": ["read"]
    }
  },
  "metadata": {
    "version": "1.0.2",
    "author": "RichJsonSystem"
  }
}
```

## Key Behaviors to Remember
- **Extension Stripping:** Notice how `admin.json` simply becomes the key `"admin"`. This makes accessing your data in code much cleaner (e.g., `projectData.profiles.admin`).
- **Caching Efficiency:** If you have `fileCacheEnabled` set to `true` in your configuration, calling `readRichJsonFile("./data/metadata.json")` a second time will return the object instantly from memory without touching the hard drive.
- **Automatic Parsing:** You don't need to manually call a "resolve" function. Both `readRichJsonFile` and `readRichJsonDirectory` run `parseRichJson` internally, so all your `$env`, `$ref`, and class mappings are already active in the returned object.

### Author’s Recommendation: next read [[Helper]]
