# While Loops

A `while` loop repeats as long as its condition is true. Unlike a `for` loop, the initialization and update are usually written separately.

```javascript
let i = 0;
while (i <= 5) {
  if (i % 2 !== 0) console.log(i);
  i++;
}
```

The condition is checked before the loop body runs. If the condition is false at the start, the body does not run at all.

Use `while` when repetition depends on a condition rather than a simple counter structure. Be careful to update the value that controls the condition; otherwise the loop may never end.
