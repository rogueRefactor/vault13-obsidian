# Assignment Operators

Assignment stores a value in a variable. The basic assignment operator is `=`.

```javascript
let x = 10;
```

Compound assignment operators combine an operation with assignment. They are shorter forms of a common update pattern:

```javascript
x = x + 5;
x += 5;

x = x * 3;
x *= 3;
```

Both forms produce the same update, but the compound version emphasizes that the current value is being modified. This is especially useful in loops and accumulators, where a variable repeatedly changes based on its previous value.
