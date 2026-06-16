# Iterating an Array

Arrays can be iterated with `for...of` when the program needs each value.

```javascript
const numbers = [1, 2, 3];

for (let number of numbers) {
  console.log(number);
}
```

The `forEach` method expresses the same idea using a callback:

```javascript
numbers.forEach((number, index) => console.log(index, number));
```

`forEach` can provide both the element and the index. Use whichever form makes the operation clearer in context.
