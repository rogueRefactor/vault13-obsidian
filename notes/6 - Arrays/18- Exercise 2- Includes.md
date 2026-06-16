# Exercise: Includes

This exercise recreates the behavior of `Array.prototype.includes` manually.

```javascript
function includes(array, searchElement) {
  for (let element of array) {
    if (element === searchElement) return true;
  }
  return false;
}
```

The function returns as soon as a match is found. If the loop finishes without finding one, the value is not present.
