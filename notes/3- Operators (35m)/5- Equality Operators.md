# Equality Operators

JavaScript has strict equality and loose equality. Strict equality checks both value and type.

```javascript
console.log(1 === 1);   // true
console.log('1' === 1); // false
```

Loose equality allows type conversion before comparison:

```javascript
console.log('1' == 1);  // true
console.log(true == 1); // true
```

The strict operators are usually preferred because they avoid hidden conversions. With `===` and `!==`, the comparison means exactly what it appears to mean: same type and same value.

> [!warning]
> Loose equality can make unrelated-looking values compare as equal because JavaScript converts one side before comparing. Prefer strict equality unless you intentionally want coercion.
