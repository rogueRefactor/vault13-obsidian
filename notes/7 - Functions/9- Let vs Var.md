# Let vs Var

`let` and `const` are block-scoped. `var` is function-scoped, which can lead to surprising behavior.

```javascript
function start() {
  for (var i = 0; i < 5; i++) {
    console.log(i);
  }

  console.log(i); // accessible because var is function-scoped
}
```

With `let`, the loop variable belongs to the loop block and is not visible after the loop.

At the global level, `var` also attaches a property to the global object in browsers, while `let` does not. Prefer `let` and `const` in modern JavaScript because their scope is clearer and safer.
