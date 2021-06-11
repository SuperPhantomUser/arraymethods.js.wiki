# GetDimension

The `getDimension` method returns the dimension of the array.

**Array types:** 1d+  
**Returns:** integer

**Arguments:**
- array

**Examples:**
```js
const array = ["a", "b", "c", "d"];
console.log(Arrays.getDimension(array));
// Returns: 1
```
```js
const array = [
	["a", "b", "c", "d"],
	["e", "f", "g", "h"]
];
console.log(Arrays.getDimension(array));
// Returns: 2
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
console.log(Arrays.getDimension(array));
// Returns: 3
```