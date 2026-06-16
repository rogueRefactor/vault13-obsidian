# For...of

`for...of` iterates over the values in an iterable object such as an array.

```javascript
const colors = ['red', 'green', 'blue'];

for (let color of colors) {
  console.log(color);
}
```

Unlike `for...in`, which gives property keys or indexes, `for...of` gives each element value directly. This makes it cleaner when the program needs array elements rather than their positions.

Use `for...of` when the intent is “process each value in this collection.”
