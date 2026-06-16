# Exercise: Max of Two Numbers

The task is to write a function that returns the larger of two numbers. The decision has only two possible outcomes, so it can be expressed with either `if...else` or the ternary operator.

```javascript
function max(a, b) {
  return a > b ? a : b;
}
```

The function should return the value rather than print it. Returning makes the function reusable: the caller can log it, store it, or use it inside another expression.
