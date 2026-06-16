# Infinite Loops

An infinite loop occurs when the loop condition never becomes false. This often happens when the update step is missing or incorrect.

```javascript
let i = 0;
while (i < 5) {
  console.log(i);
  // i is never incremented
}
```

The loop above keeps printing because `i` remains `0`, so `i < 5` is always true.

Every loop should have a clear path toward termination. For counter-based loops, verify that the counter changes in the right direction. For condition-based loops, verify that something inside or around the loop can eventually make the condition false.

> [!warning]
> Infinite loops can freeze a browser tab or consume CPU in Node. Stop execution and inspect the loop condition and update step.
