# Finding Primitive Elements in Arrays

For primitive values, arrays can be searched with `indexOf`, `lastIndexOf`, and `includes`.

```javascript
const numbers = [1, 2, 3, 1, 4];

numbers.indexOf(1);      // 0
numbers.lastIndexOf(1);  // 3
numbers.includes(1);     // true
```

`indexOf` returns the first matching index or `-1` when the value is not found. `includes` expresses the common yes-or-no question more directly.

These methods use strict equality, so both value and type must match.
