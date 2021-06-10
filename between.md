# Between

The `between` method returns an array of all the items between two specified items.

**Array types:** 1d  
**Returns:** array

**Arguments:**
- array
- start item
- end item

**Examples:**
```js
const array = ["a", "b", "c", "d"];
console.log(Arrays.between(array, "a", "d"));
// Returns: ["b", "c"]
```
```js
const array = ["a", "b", "c", "d"];
console.log(Arrays.between(array, "c", "d"));
// Returns: []
```