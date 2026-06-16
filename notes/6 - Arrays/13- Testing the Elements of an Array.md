# Testing Array Elements

`every` and `some` test elements against a predicate.

```javascript
const numbers = [1, 2, 3];

const allPositive = numbers.every(value => value >= 0);
const atLeastOnePositive = numbers.some(value => value >= 0);
```

`every` returns true only if all elements pass the test. It stops as soon as one element fails. `some` returns true if at least one element passes and stops as soon as it finds a match.

Use these methods when the question is about the collection as a whole rather than about transforming or returning the elements.
