# Joining Arrays and Splitting Strings

`join` combines array elements into a string with a chosen separator.

```javascript
const numbers = [1, 2, 3];
const joined = numbers.join(',');
```

For strings, `split` performs the opposite kind of operation: it breaks a string into an array.

```javascript
const message = 'This is my first message';
const parts = message.split(' ');
const combined = parts.join('-');
```

This pair is useful for transformations such as generating URL slugs from text.
