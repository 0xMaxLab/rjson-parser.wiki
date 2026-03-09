# Welcome!

`RichJSON` is a powerful extension of the JSON format, \
designed to make your JSON data highly modular and more compressed.

## Key Features
* RichJSON does not violate any JSON format conventions,  
which means it can still be read by any standard JSON parser or editor.  
* What makes RichJSON special compared to normal JSON files is its **modularity**, achieved through features such as:
  * referencing JSON objects/files/folders/envs
  * inheriting JSON objects/files/folders/envs
  * nested string interpolations
  * commands
* And if that weren’t enough, you can also create **custom modules** to implement new commands for your specific use cases.  
And yes, there *will* be use cases... I promise!

## How does it look like?
### 1. Just create a JSON file
```js
{ // root object
	"data": {
		"data0": "value",
		"data1": "value",
		"data2": "value"
	},
	"reference_of_data": "$ref:data" // this is were the magic happens $ref is a RichJson command,
                                     // which will resolve the path starting at the file root
}
```

### 2. Read the file with the raptor function `readRichJsonFile`
```js
var obj = readRichJsonFile(<filepath>);
```

### How will the result object (file) look like?
```js
{ // root struct
	"data": { // this object has the same reference id as the "reference_of_data" object
		"data0": "value",
		"data1": "value",
		"data2": "value"
	},
	"reference_of_data": { // this object has the same reference id as the "data" object
		"data0": "value",
		"data1": "value",
		"data2": "value"
	}
}
```

And of course you do not have to name your field "reference_of_data" in order to use the command `$ref`.
Member names are only relevant for path declarations.

Yours,\
Maximilian

## PS: Start by understanding [[Command Categories]].
