# Exercise: Except

The function returns a new array excluding values listed in another array.

```javascript
function except(array, excluded) {
  const output = [];
  for (let element of array) {
    if (!excluded.includes(element)) {
      output.push(element);
    }
  }
  return output;
}
```

The original array is not modified. The exclusion list acts as a filter rule for deciding which elements should be copied to the output.
