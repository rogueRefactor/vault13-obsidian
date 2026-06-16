# Exercise: Array from Range

The function creates an array containing every number between `min` and `max`, inclusive.

```javascript
function arrayFromRange(min, max) {
  const output = [];
  for (let i = min; i <= max; i++) {
    output.push(i);
  }
  return output;
}
```

The loop controls the numeric range, while `push` builds the result. The function returns the array so the caller can use it later.
