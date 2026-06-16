# Exercise: FizzBuzz

FizzBuzz tests ordered conditional reasoning. A number divisible by both `3` and `5` should produce `FizzBuzz`; divisible only by `3` produces `Fizz`; divisible only by `5` produces `Buzz`; non-numbers are invalid; all other numbers return the input.

```javascript
function fizzBuzz(input) {
  if (typeof input !== 'number') return NaN;
  if (input % 3 === 0 && input % 5 === 0) return 'FizzBuzz';
  if (input % 3 === 0) return 'Fizz';
  if (input % 5 === 0) return 'Buzz';
  return input;
}
```

The combined case must be checked before the individual cases. Otherwise a number like `15` would match the `3` branch too early.
