# Columns

The `columns` method returns the number of columns

**Array types:** 2d+  
**Returns:** integer

**Arguments:**
- array
- type (optional)

**Examples:**
```js
const array = [
	["a", "b", "c", "d"],
	["e", "f", "g", "h"]
];
console.log(Arrays.columns(array));
// Returns: 4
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
console.log(Arrays.columns(array));
// Returns: 2
```