# Constants

A constant is a named value that should not be reassigned. Use `const` when the binding should stay fixed after initialization.

```javascript
const interestRate = 0.3;
```

Trying to assign a new value to the same constant is an error:

```javascript
interestRate = 1;
```

The distinction between `let` and `const` is a signal of intent. If a binding should change, use `let`. If it should not be reassigned, prefer `const`. This makes the program easier to reason about because the reader immediately knows which names are stable.

> [!info]
> `const` prevents reassignment of the variable binding. For objects and arrays, the contents can still be changed unless additional techniques are used to freeze them.
