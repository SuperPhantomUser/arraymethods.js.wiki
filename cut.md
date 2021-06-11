# Cut

The `cut` method returns a 2d array with the first half of the array at index 0 and the second half at index 1. If there are an odd number of items, the first half will have the extra item.

**Array types:** 1d  
**Returns:** array

**Arguments:**
- array

**Examples:**
```js
const array = ["a", "b", "c", "d"];
console.log(Arrays.cut(array));
// Returns: [["a", "b"], ["c", "d"]]
```
```js
const array = ["a", "b", "c", "d", "e"];
console.log(Arrays.cut(array));
// Returns: [["a", "b", "c"], ["d", "e"]]
```