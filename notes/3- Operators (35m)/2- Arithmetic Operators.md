# Arithmetic Operators

Arithmetic operators perform numeric calculations.

```javascript
let x = 10;
let y = 3;

console.log(x + y); // addition
console.log(x - y); // subtraction
console.log(x * y); // multiplication
console.log(x / y); // division
console.log(x % y); // remainder
console.log(x ** y); // exponentiation
```

Increment and decrement operators change a value by one:

```javascript
let x = 10;
console.log(++x); // 11
console.log(x++); // 11, then x becomes 12
```

The prefix form updates before the value is used. The postfix form returns the old value first and updates afterward. That timing difference only matters when the expression's result is being used immediately.
