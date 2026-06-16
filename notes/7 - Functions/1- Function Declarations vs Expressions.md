# Function Declarations vs Function Expressions

A function declaration defines a named function as a statement.

```javascript
function walk() {
  console.log('walk');
}
```

A function expression creates a function value and assigns it to a variable.

```javascript
const run = function() {
  console.log('run');
};
```

Because functions are values, a function expression can be stored in a variable, passed around, or assigned to another variable. If the function expression has no name after `function`, it is anonymous.

The important distinction becomes visible with hoisting: declarations can be called before they appear in the source file; expressions cannot be used before the variable has been initialized.
