# FindItem

The `findItem` method returns an item using coordinates.

**Array types:** 2d+  
**Returns:** any

**Arguments:**
- array
- coordinates (any)

**Examples:**
```js
const array = [
	["a", "b", "c", "d"],
	["e", "f", "g", "h"]
];
console.log(Arrays.findItem([1, 1]));
// Returns: "f"
```
```js
const array = [
	["a", "b", "c", "d"],
	["e", "f", "g", "h"]
];
console.log(Arrays.findItem(new Arrays.Coordinates(0, 3)));
// Returns: "d"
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
console.log(Arrays.findItem({ row: 0, column: 1, layer: 0 }));
// Returns: "e"
```