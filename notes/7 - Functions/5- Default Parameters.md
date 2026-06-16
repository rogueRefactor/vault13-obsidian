# Default Parameters

Default parameters supply fallback values when arguments are missing or `undefined`.

```javascript
function interest(principal, rate = 3.5, years = 5) {
  return principal * rate / 100 * years;
}
```

This is cleaner than manually checking whether each argument is `undefined` inside the function.

Once a parameter has a default value, later parameters should generally have defaults too. Otherwise callers may need to pass `undefined` just to reach a later argument, which makes calls harder to read.
