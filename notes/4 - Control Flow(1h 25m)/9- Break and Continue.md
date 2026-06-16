# Break and Continue

`break` and `continue` change the normal flow of a loop. `break` exits the loop completely. `continue` skips the rest of the current iteration and moves to the next one.

```javascript
let i = 0;
while (i <= 10) {
  if (i === 5) break;
  console.log(i);
  i++;
}
```

Here the loop stops when `i` reaches `5`.

```javascript
let i = 0;
while (i <= 10) {
  if (i % 2 === 0) {
    i++;
    continue;
  }
  console.log(i);
  i++;
}
```

`continue` is useful when a case should be skipped, but overusing it can make loop flow harder to follow. Prefer clear conditions when possible.
