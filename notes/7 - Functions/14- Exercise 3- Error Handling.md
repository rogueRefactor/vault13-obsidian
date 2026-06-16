# Exercise: Error Handling

The counting function should reject invalid input. If the first argument is not an array, the function throws an error.

```javascript
function countOccurrences(array, searchElement) {
  if (!Array.isArray(array)) {
    throw new Error('Invalid array.');
  }

  return array.reduce((accumulator, current) => {
    const occurrence = current === searchElement ? 1 : 0;
    return accumulator + occurrence;
  }, 0);
}
```

The caller can wrap the call in `try...catch` to handle the error. This separates validation inside the function from the response chosen by the caller.
