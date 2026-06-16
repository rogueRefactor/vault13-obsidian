# Do While Loops

A `do...while` loop runs the body first and checks the condition afterward.

```javascript
let i = 0;
do {
  if (i % 2 !== 0) console.log(i);
  i++;
} while (i <= 5);
```

Because the condition is evaluated after the body, a `do...while` loop always runs at least once. This is the main difference from a `while` loop.

Use it only when one execution is required before the condition can meaningfully be checked. Otherwise, a regular `while` or `for` loop is usually easier to read.
