# Arrays

An array stores an ordered list of values. It is useful when a program needs a collection rather than one named value.

```javascript
let selectedColors = ['red', 'blue'];
console.log(selectedColors[0]);
```

Array indexes start at `0`, so the first element is at index `0`, the second at index `1`, and so on. Elements can be replaced or added by assigning to an index:

```javascript
selectedColors[2] = 'green';
```

Arrays in JavaScript are dynamic. They can grow, and their elements do not all have to be the same type, although mixing unrelated types often makes code harder to understand.

An array is also an object, so it has properties and methods. The `length` property tells how many elements the array currently contains.
