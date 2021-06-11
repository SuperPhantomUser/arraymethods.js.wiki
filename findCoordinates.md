# FindCoordinates

The `findCoordinates` method returns a Coordinates Constructor of an item.

**Array types:** 2d+  
**Returns:** Coordinates Constructor

**Arguments:**
- array
- item

**Examples:**
```js
const array = [
	["a", "b", "c", "d"],
	["e", "f", "g", "h"]
];
console.log(Arrays.findCoordinates(array, "c"));
// Returns: Coordinates { row: 0, column: 2 }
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
console.log(Arrays.findCoordinates(array, "l"));
// Returns: Coordinates { row: 1, column: 0, layer: 3 }
```