# AllIndexesOf

The `allIndexesOf` method returns an array of every index of an item.

**Array types:** 1d  
**Returns:** array<integer>

**Arguments:**
- array
- item

**Examples:**
```js
const array = ["a", "b", "c", "d"];
console.log(Arrays.allIndexesOf(array, "b"));
// Returns: [1]
```
```js
const array = ["a", "b", "b", "c"];
console.log(Arrays.allIndexesOf(array, "b"));
// Returns: [1, 2]
```