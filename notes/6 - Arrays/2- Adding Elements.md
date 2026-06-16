# Adding Elements to Arrays

JavaScript arrays provide different methods depending on where the new element should go.

```javascript
const numbers = [3, 4];

numbers.push(5, 6);      // end
numbers.unshift(1, 2);   // beginning
numbers.splice(2, 0, 'a', 'b'); // middle
```

`push` appends to the end. `unshift` inserts at the beginning. `splice` can insert into the middle: the first argument is the start index, the second is how many elements to delete, and the remaining arguments are inserted.

Choose the method based on the position where the collection should change.
