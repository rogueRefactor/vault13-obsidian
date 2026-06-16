# Filtering an Array

`filter` creates a new array containing only elements that satisfy a predicate.

```javascript
const numbers = [1, -1, 2, 3];
const filtered = numbers.filter(value => value >= 0);
```

The original array is not changed. The predicate returns true for values that should be included in the result.

Filtering is a declarative way to express selection. Instead of manually creating an empty array and pushing matches into it, the code states the rule for keeping elements.
