# Exercise: Stars

The stars exercise builds a simple pattern by nesting repetition. The outer loop controls the row number; the inner logic creates the number of stars for that row.

```javascript
function showStars(rows) {
  for (let row = 1; row <= rows; row++) {
    let pattern = '';
    for (let i = 0; i < row; i++) {
      pattern += '*';
    }
    console.log(pattern);
  }
}
```

The key is that each row depends on the current row number. The program does not need separate code for each line; the loop variable describes the pattern.
