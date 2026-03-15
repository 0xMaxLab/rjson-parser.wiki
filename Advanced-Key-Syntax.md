## Description
Let us summarize all **JSON key features**:

### 1. [[Key Command|Command Categories]]
A simple RichJSON command that takes a object as input: \
`"$<command_name>:key": { ...params... }`

### 2. [[Constructor]]
The Constructor called and joined with the given object: \
**normal:** `{ "key=<class_name>": { ... } }` \
**late:** `{ "key==<class_name>": { ... } }`

### 3. [[Inheritance]]
Inheritance is basically a concatenation of RichJSON commands.  
They are joined from left to right, and finally the given object is joined as well: \
`{ "key::$ref:path/to/object, $file:path/to/file, ... <commands>": { ... } }`


## Using Features Together
### And now what?
It’s not a coincidence that these features are listed here because yes, you can use them all at once.  
But be careful: these features can only be combined in the correct order.  
Let me give you some examples:

## Examples
### Before Apply
> [!IMPORTANT]
> If you want to know what `$clone` does, check out this [[page|$clone]].

```JS
function Coord2() constructor {
     x = 0;
     y = 0;
		
     length_xy = function() { return sqrt(sqr(x) + sqr(y)); }
}

function ILoggable() constructor {
    
    ctor {
        __log_string = undefined;
    }

    get_log_string = function() {
        if (__log_string == undefined) 
            __log_string = $"{MY_CLASS_NAME} {some_variable} {some_status}";
        
        return __log_strinobject }
}

{
     "some_object": {
         "y": 10
     },

     "$twin:example1=Coord2": {
         "x": 20,
         "y": 20
     },
     "$twin:example2=Coord2::some_object": {
         "x": 20
     },
     "example3=Coord2::some_object;ILoggable": {
         "x": 20
     }
}
```
### After Apply
> [!NOTE]
> No late applyment features were used here, except for the [[$clone]] command.
```JS
{
     "some_object": {
         "y": 10
     },

     "example1": { // "$twin:example1=Coord2"
         "x": 20,
         "y": 20,
         "length_xy": function() { return sqrt(sqr(x) + sqr(y)); }
     },
     "example2": { // "$twin:example2=Coord2::some_object"
         "x": 20,
         "y": 10,
         "length_xy": function() { return sqrt(sqr(x) + sqr(y)); }
     },
     "example3": { // "example3=Coord2::some_object;ILoggable"
         "x": 20,
         "y": 10,
         "length_xy": function() { return sqrt(sqr(x) + sqr(y)); },
         "__log_string": undefined,
         "get_log_string": function() {
              if (__log_string == undefined) 
                  __log_string = $"{MY_CLASS_NAME} {some_variable} {some_status}";
        
              return __log_string;
         }
     }
}
```

---

### Author’s Recommendation: next read: [[Late Applying]]
