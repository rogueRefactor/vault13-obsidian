# Exercise: Moving an Element

Moving an element means removing it from one index and inserting it at another. The function should also guard against invalid target positions.

```javascript
function move(array, index, offset) {
  const position = index + offset;
  if (position >= array.length || position < 0) {
    console.error('Invalid offset');
    return;
  }

  const output = [...array];
  const element = output.splice(index, 1)[0];
  output.splice(position, 0, element);
  return output;
}
```

`splice` first removes the element and returns it in an array. A second `splice` inserts that element at the new position. Copying with spread avoids mutating the original array.
