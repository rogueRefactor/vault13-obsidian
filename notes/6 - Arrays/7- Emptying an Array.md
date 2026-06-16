# Emptying an Array

An array can be emptied in several ways, but the best choice depends on whether other variables reference the same array.

```javascript
let numbers = [1, 2, 3, 4];
numbers = [];
```

Reassigning creates a new empty array for that variable. Other references still point to the old array.

```javascript
numbers.length = 0;
```

Setting `length` to `0` mutates the existing array, so all references see it as empty. `splice(0, numbers.length)` also mutates the same array.

Use mutation when other references must observe the emptied collection.
