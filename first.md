# First

The `first` method returns an array of the first number of items.

**Array types:** 1d  
**Returns:** array

**Arguments:**
- array
- number of items (optional)

**Examples:**
```js
const array = ["a", "b", "c", "d"];
console.log(Arrays.first(array));
// Returns: ["a"]
```
```js
const array = ["a", "b", "c", "d"];
console.log(Arrays.first(array, 3));
// Returns: ["a", "b", "c"]
```