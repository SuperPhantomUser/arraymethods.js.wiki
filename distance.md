# Distance

The `distance` method returns the distance between 2 items, INCLUDING the second item.

**Array types:** 1d  
**Returns:** integer

**Arguments:**
- array
- first item
- second item

**Examples:**
```js
const array = ["a", "b", "c", "d"];
console.log(Arrays.distance(array, "a", "b"));
// Returns: 1
```
```js
const array = ["a", "b", "c", "d"];
console.log(Arrays.distance(array, "a", "d"));
// Returns: 3
```