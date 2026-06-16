# Hoisting

Hoisting is JavaScript's behavior of moving function declarations to the top of their scope during execution preparation. This is why a function declaration can be called before its definition appears in the file.

```javascript
walk();

function walk() {
  console.log('walk');
}
```

Function expressions do not work the same way:

```javascript
run(); // error

const run = function() {
  console.log('run');
};
```

The variable declaration exists in its scope, but the function value is not assigned until execution reaches that line. Treat function expressions like other values: define them before use.
