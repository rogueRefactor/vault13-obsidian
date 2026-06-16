# Exercise: Count Truthy Values

The goal is to count how many values in an array are truthy. JavaScript treats `false`, `0`, empty string, `null`, `undefined`, and `NaN` as falsy; other values are truthy.

```javascript
function countTruthy(array) {
  let count = 0;
  for (let value of array) {
    if (value) count++;
  }
  return count;
}
```

The `if (value)` condition relies on JavaScript's truthiness conversion. The function is not checking for `true` specifically; it is counting all values that behave as true in a condition.
