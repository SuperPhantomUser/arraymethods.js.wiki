# ColumnIncludes

The `columnIncludes` method returns a boolean of whether or not a specific column includes an item

**Array types:** 2d+  
**Returns:** boolean

**Arguments:**
- array
- index
- item

**Examples:**
```js
const array = [
	["a", "b", "c", "d"],
	["e", "f", "g", "h"]
];
console.log(Arrays.columnIncludes(array, 2, "c"));
// Returns: true
```
```js
const array = [
	[
		["a", "b", "c", "d"],
		["e", "f", "g", "h"]
	],
	[
		["i", "j", "k", "l"],
		["m", "n", "o", "p"]
	]
];
console.log(Arrays.columnIncludes(array, 1, "d"));
// Returns: false
```