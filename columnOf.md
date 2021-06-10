# ColumnOf

The `columnOf` method returns an array of a column that includes an item

**Array types:** 2d+  
**Returns:** array

**Arguments:**
- array
- item

**Examples:**
```js
const array = [
	["a", "b", "c", "d"],
	["e", "f", "g", "h"]
];
console.log(Arrays.columnOf(array, "f"));
// Returns: ["b", "f"]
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
console.log(Arrays.columnOf(array, "l"));
// Returns: [["a", "b", "c", "d"], ["i", "j", "k", "l"]]
```