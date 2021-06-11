# Coordinates Constructor

The Coordinates Constructor is an easy and helpful way to keep track of item coordinates. Sometimes there are a lot of items to keep track of and the Coordinates Constructor can help keep, change, and uniquely use the indexes and placements of those items.  
If an argument is Coordinates Constructor coordinates (any), this is acceptable.

## Creation
```js
let coords = new Arrays.Coordinates(1, 5, 4);
```
This will create a new Coordinates Constructor. The 3 parameters are the default row, column, and layer of the Coordinates. Column and layer are optional, but if you don't specify a row, it will be automatically set to 0.

## Properties
It has `row`, `column`, and `layer` properties. The row is the only property required.

## Methods
These are methods that you can use from the Coordinates Constructor.

### FindItemInArray

The `findItemInArray` method returns the item in an array using the Coordinates

**Array types:** 1d+  
**Returns:** any

**Arguments:**
- array

**Examples:**
```js
const array = ["a", "b", "c", "d"];
const coords = new Arrays.Coordinates(2);
console.log(coords.findItemInArray(array));
// Returns: "c"
```
```js
const array = [
	["a", "b", "c", "d"],
	["e", "f", "g", "h"]
];
const coords = new Arrays.Coordinates(1, 2);
console.log(coords.findItemInArray(array));
// Returns: "g"
```

### SetItemInArray

The `setItemInArray` method returns an altered array with a changed item using the Coordinates

**Array types:** 1d+  
**Returns:** array

**Arguments:**
- array
- item

**Examples:**
```js
const array = ["a", "b", "c", "d"];
const coords = new Arrays.Coordinates(1);
console.log(coords.setItemInArray(array, "e");
// Returns: ["a", "e", "c", "d"]
```
```js
const array = [
	["a", "b", "c", "d"],
	["e", "f", "g", "h"]
];
const coords = new Arrays.Coordinates(1, 2);
console.log(coords.setItemInArray(array, "i");
// Returns: [["a", "b", "c", "d"], ["e", "f", "i", "h"]]
```

### IncreaseRow

Use the `increaseRow` method to increase a row inside a Coordinates Constructor.

**Arguments:**
- integer

```js
const coords = new Arrays.Coordinates(1, 3, 4);
console.log(coords.increaseRow(2));
// Returns: Coordinates { row: 3, column: 3, layer: 4 }
```

### IncreaseColumn

Use the `increaseColumn` method to increase a column inside a Coordinates Constructor.

**Arguments:**
- integer

```js
const coords = new Arrays.Coordinates(1, 3, 4);
console.log(coords.increaseColumn(3));
// Returns: Coordinates { row: 1, column: 6, layer: 4 }
```

### IncreaseLayer

Use the `increaseLayer` method to increase a layer inside a Coordinates Constructor.

**Arguments:**
- integer

```js
const coords = new Arrays.Coordinates(1, 3, 4);
console.log(coords.increaseLayer(1));
// Returns: Coordinates { row: 1, column: 3, layer: 5 }
```

### IncreaseLocal

Use the `increaseLocal` method to increase the deepest coordinate inside a Coordinates Constructor.

**Arguments:**
- integer

```js
const coords = new Arrays.Coordinates(2);
console.log(coords.increaseLocal(2));
// Returns: Coordinates { row: 4 }
```
```js
const coords = new Arrays.Coordinates(1, 3);
console.log(coords.increaseLocal(2));
// Returns: Coordinates { row: 1, column: 5 }
```
```js
const coords = new Arrays.Coordinates(6, 5, 4);
console.log(coords.increaseLocal(2));
// Returns: Coordinates { row: 6, column: 5, layer: 6 }
```

### IncreaseAll

Use the `increaseAll` method to increase each coordinate inside a Coordinates Constructor.

**Arguments:**
- integer

```js
const coords = new Arrays.Coordinates(2);
console.log(coords.increaseAll(2));
// Returns: Coordinates { row: 4 }
```
```js
const coords = new Arrays.Coordinates(1, 3);
console.log(coords.increaseAll(2));
// Returns: Coordinates { row: 3, column: 5 }
```
```js
const coords = new Arrays.Coordinates(6, 5, 4);
console.log(coords.increaseAll(2));
// Returns: Coordinates { row: 8, column: 7, layer: 6 }
```

### IncreaseBy

Use the `increaseBy` method to increase each coordinate by a different coordinate inside a Coordinates Constructor.

**Arguments:**
- coordinates (any)

```js
const coords = new Arrays.Coordinates(6, 5, 4);
console.log(coords.increaseBy([1, 2, 3]));
// Returns: Coordinates { row: 7, column: 7, layer: 7 }
```
```js
const coords = new Arrays.Coordinates(6, 5, 4);
console.log(coords.increaseBy({ row: 3, column: 2, layer: 1 }));
// Returns: Coordinates { row: 9, column: 7, layer: 5 }
```
```js
const coords = new Arrays.Coordinates(6, 5, 4);
console.log(coords.increaseBy(new Arrays.Coordinates(2, 2, 2)));
// Returns: Coordinates { row: 8, column: 7, layer: 6 }
```

### ShiftLeft

Use the `shiftLeft` method to move each coordinate left - the row is the column, the column is the layer, and the layer is the row.

```js
const coords = new Arrays.Coordinates(3, 5);
console.log(coords.shiftLeft());
// Returns: Coordinates { row: 5, column: 3 }
```
```js
const coords = new Arrays.Coordinates(1, 3, 4);
console.log(coords.shiftLeft());
// Returns: Coordinates { row: 3, column: 4, layer: 1 }
```

### ShiftRight

Use the `shiftRight` method to move each coordinate right - the row is the layer, the column is the row, and the layer is the column.

```js
const coords = new Arrays.Coordinates(3, 5);
console.log(coords.shiftRight());
// Returns: Coordinates { row: 5, column: 3 }
```
```js
const coords = new Arrays.Coordinates(1, 3, 4);
console.log(coords.shiftRight());
// Returns: Coordinates { row: 4, column: 1, layer: 3 }
```

### LoseColumn

Use the `loseColumn` method to delete the column of the Coordinates. If there's a layer, that will be deleted as well.

```js
const coords = new Arrays.Coordinates(1, 2);
console.log(coords.loseColumn());
// Returns: Coordinates { row: 1 }
```
```js
const coords = new Arrays.Coordinates(3, 2, 1);
console.log(coords.loseColumn());
// Returns: Coordinates { row: 3 }
```

### LoseLayer

Use the `loseLayer` method to delete the layer of the Coordinates.

```js
const coords = new Arrays.Coordinates(4, 5, 7);
console.log(coords.loseLayer());
// Returns: Coordinates { row: 4, column: 5 }
```

### ToArray

Use the `toArray` method to convert the Coordinates Constructor into an Array Coordinates

```js
const coords = new Arrays.Coordinates(2);
console.log(coords.toArray());
// Returns: [2]
```
```js
const coords = new Arrays.Coordinates(4, 5);
console.log(coords.toArray());
// Returns: [4, 5]
```
```js
const coords = new Arrays.Coordinates(9, 6, 8);
console.log(coords.toArray());
// Returns: [9, 6, 8]
```

### ToObject

Use the `toObject` method to convert the Coordinates Constructor into an Object Coordinates

```js
const coords = new Arrays.Coordinates(2);
console.log(coords.toArray());
// Returns: { row: 2 }
```
```js
const coords = new Arrays.Coordinates(4, 5);
console.log(coords.toArray());
// Returns: { row: 4, column: 5 }
```
```js
const coords = new Arrays.Coordinates(9, 6, 8);
console.log(coords.toArray());
// Returns: { row: 9, column: 6, layer: 8 }
```