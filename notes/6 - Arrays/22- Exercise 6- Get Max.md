# Exercise: Get Max

The maximum element can be found by carrying the largest value seen so far.

```javascript
function getMax(array) {
  if (array.length === 0) return undefined;

  return array.reduce((a, b) => (a > b ? a : b));
}
```

With no initial value, `reduce` starts with the first element as the accumulator. For an empty array, there is no value to compare, so the function handles that case before reducing.
