# For Loops

A `for` loop repeats a block of code while a condition remains true. It is commonly used when the number of repetitions is known or controlled by a counter.

```javascript
for (let i = 0; i < 5; i++) {
  console.log('Hello World', i);
}
```

The loop has three parts: initialization, condition, and increment. Initialization runs once. The condition is checked before every iteration. The increment runs after each iteration.

The same structure can count upward or downward:

```javascript
for (let i = 5; i >= 1; i--) {
  console.log(i);
}
```

A loop is useful when the same logic should run repeatedly with a changing value.
