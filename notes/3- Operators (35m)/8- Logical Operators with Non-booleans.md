# Logical Operators with Non-Boolean Values

Logical operators in JavaScript do not only work with literal booleans. They use truthy and falsy values, and they return one of the original operands rather than always returning `true` or `false`.

Falsy values include:

- `false`
- `0`
- `''`
- `null`
- `undefined`
- `NaN`

Everything else is truthy.

The `||` operator returns the first truthy operand it finds. This makes it useful for default values:

```javascript
let userColor = undefined;
let defaultColor = 'blue';
let currentColor = userColor || defaultColor;
```

`&&` returns the first falsy operand, or the last operand if all are truthy. This behavior is called short-circuit evaluation: JavaScript stops as soon as the result is already determined.

> [!warning]
> A logical expression may return a string, number, object, or other value. Do not assume `&&` and `||` always return booleans.
