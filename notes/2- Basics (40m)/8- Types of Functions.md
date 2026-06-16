# Types of Functions

Functions commonly fall into two broad roles: performing an action or calculating a value.

A function that performs an action may produce a visible side effect such as logging to the console:

```javascript
function greet(name) {
  console.log('Hello ' + name);
}
```

A function that calculates a value should return that value to its caller:

```javascript
function square(number) {
  return number * number;
}

let result = square(2);
```

`return` sends a value out of the function. Without a return value, the caller cannot directly use the result of the computation. This distinction matters because it affects how functions are combined: action functions do something now; value-returning functions can be used inside larger expressions.
