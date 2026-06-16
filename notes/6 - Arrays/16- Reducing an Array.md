# Reducing an Array

`reduce` turns an array into a single accumulated result. A manual sum uses an accumulator variable:

```javascript
let sum = 0;
for (let n of numbers) {
  sum += n;
}
```

`reduce` packages that pattern into an array method:

```javascript
const sum = numbers.reduce((accumulator, currentValue) => {
  return accumulator + currentValue;
}, 0);
```

The accumulator carries the result built so far. The current value is the element being processed now. The second argument, `0`, is the initial accumulator value.

If no initial value is provided, JavaScript uses the first array element as the initial accumulator and starts with the second element. Providing the initial value often makes the logic clearer.
