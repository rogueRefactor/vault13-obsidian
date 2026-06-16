# Removing Elements from Arrays

Arrays provide methods for removing elements from different positions.

```javascript
const numbers = [1, 2, 3, 4];

const last = numbers.pop();       // end
const first = numbers.shift();    // beginning
const middle = numbers.splice(1, 2); // middle
```

`pop` removes from the end, `shift` removes from the beginning, and `splice` removes from a chosen index. `splice(start, deleteCount)` removes `deleteCount` elements beginning at `start`.

These methods mutate the original array and return the removed elements or element.
