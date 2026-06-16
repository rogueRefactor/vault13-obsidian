# Try and Catch

`try...catch` handles errors that may occur during execution. Code that might throw is placed in the `try` block; recovery or reporting logic goes in `catch`.

```javascript
try {
  person.fullName = null;
} catch (e) {
  console.log(e);
}
```

Throwing an error interrupts the normal flow. Catching it prevents the entire program from crashing and gives the program a place to respond.

Use exceptions for exceptional situations, such as invalid input that prevents a function or setter from doing its job correctly.
