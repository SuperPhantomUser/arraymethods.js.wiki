# FindMultipleCoordinates

The `findMultipleCoordinates` method returns an array of Coordinates Constructors of an item.

**Array types:** 2d+  
**Returns:** array<Coordinates Constructor>

**Arguments:**
- array
- item

**Examples:**
```js
const array = [
	["a", "b", "c", "d"],
	["e", "f", "g", "h"]
];
console.log(Arrays.findMultipleCoordinates(array, "c"));
// Returns: [Coordinates { row: 0, column: 2 }]
```
```js
const array = [
	["a", "b", "c", "d"],
	["e", "f", "g", "b"]
];
console.log(Arrays.findMultipleCoordinates(array, "b"));
// Returns: [Coordinates { row: 0, column: 1 }, Coordinates { row: 1, column: 3 }]
```
```js
const array = [
	[
		["a", "b", "c", "d"],
		["e", "f", "a", "h"]
	],
	[
		["i", "j", "a", "l"],
		["m", "n", "o", "p"]
	]
];
console.log(Arrays.findMultipleCoordinates(array, "a"));
// Returns: [Coordinates {row: 0, column: 0, layer: 0}, Coordinates {row: 0, column: 1, layer: 2}, Coordinates {row: 1, column: 0, layer: 2}]
```