# Functions Are Objects

In JavaScript, functions are objects. They can have properties and methods, and they are created by the `Function` constructor internally.

```javascript
function Circle(radius) {
  this.radius = radius;
}

console.log(Circle.name);
console.log(Circle.length);
```

Because functions are objects, methods such as `call`, `apply`, and `bind` exist on functions. These methods can control how a function is invoked and what value `this` receives.

This explains why constructor functions can be passed around, inspected, and invoked in different ways. A function is executable behavior, but it is also a value in the object system.
