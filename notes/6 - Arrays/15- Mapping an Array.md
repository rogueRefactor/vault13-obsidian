# Mapping an Array

`map` transforms each element of an array into a new value. It returns a new array with the transformed results.

```javascript
const numbers = [1, -1, 2, 3];
const items = numbers
  .filter(n => n >= 0)
  .map(n => ({ value: n }));
```

Filtering selects which values remain. Mapping changes the shape of those values. Because both methods return arrays, they can be chained.

When returning an object literal directly from an arrow function, wrap it in parentheses so JavaScript treats it as an expression rather than a function body.
