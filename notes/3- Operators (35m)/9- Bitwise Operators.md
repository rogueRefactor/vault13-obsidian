# Bitwise Operators

Bitwise operators work on the binary representation of numbers. They are less common in everyday application code, but they are useful for compact flags and low-level operations.

A bit represents one binary position: `0` or `1`. The bitwise OR operator `|` turns on a bit if it is on in either operand. The bitwise AND operator `&` keeps a bit on only if it is on in both operands.

This can represent permissions:

```javascript
const readPermission = 4;
const writePermission = 2;
const executePermission = 1;

let myPermission = readPermission | writePermission;
let canRead = (myPermission & readPermission) !== 0;
```

The OR operation combines permissions. The AND operation checks whether a specific permission is present.
