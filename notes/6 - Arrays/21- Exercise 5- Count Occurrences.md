# Exercise: Count Occurrences

The task counts how many times a value appears in an array. A loop version uses an accumulator:

```javascript
function countOccurrences(array, searchElement) {
  let count = 0;
  for (let element of array) {
    if (element === searchElement) count++;
  }
  return count;
}
```

The same accumulator idea can be expressed with `reduce`:

```javascript
function countOccurrences(array, searchElement) {
  return array.reduce((accumulator, current) => {
    const occurrence = current === searchElement ? 1 : 0;
    return accumulator + occurrence;
  }, 0);
}
```

The predicate contributes `1` for a match and `0` otherwise.
