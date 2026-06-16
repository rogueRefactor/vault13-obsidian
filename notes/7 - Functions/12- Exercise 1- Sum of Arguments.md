# Exercise: Sum of Arguments

The function should accept either separate numbers or an array of numbers. Normalizing the input first keeps the summing logic simple.

```javascript
function sum(...items) {
  if (items.length === 1 && Array.isArray(items[0])) {
    items = [...items[0]];
  }

  return items.reduce((a, b) => a + b);
}
```

The rest parameter gathers arguments into an array. If the caller passed a single array, the function spreads that inner array so both call styles share the same reduction step.
