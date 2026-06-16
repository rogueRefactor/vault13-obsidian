# The Rest Operator

The rest operator collects remaining arguments into a real array.

```javascript
function sum(...args) {
  return args.reduce((a, b) => a + b);
}
```

Because `args` is an array, array methods such as `reduce` are available directly.

A rest parameter must be the last parameter:

```javascript
function discount(discount, ...prices) {
  const total = prices.reduce((a, b) => a + b);
  return total * (1 - discount);
}
```

The rest operator is best read as “gather the remaining arguments into this array.”
