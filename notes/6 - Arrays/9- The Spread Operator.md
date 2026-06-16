# The Spread Operator

The spread operator expands an iterable into individual elements. It provides a clean way to combine or copy arrays.

```javascript
const first = [1, 2, 3];
const second = [4, 5, 6];

const combined = [...first, 'a', ...second, 'b'];
const copy = [...combined];
```

Spread syntax often reads more naturally than `concat` because it shows exactly where each element or array appears in the new array.

Like `slice` and `concat`, spread creates a shallow copy. Objects inside the array are still shared references.
