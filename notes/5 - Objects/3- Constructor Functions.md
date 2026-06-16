# Constructor Functions

A constructor function creates objects using the `new` operator. By convention, constructor names use PascalCase.

```javascript
function Circle(radius) {
  this.radius = radius;
  this.draw = function() {
    console.log('draw');
  };
}

const circle = new Circle(1);
```

When `new` is used, JavaScript creates an empty object, sets `this` to point to that object, and returns the object automatically unless another object is returned explicitly.

Constructor functions and factory functions both create objects. The difference is the calling style and the way the new object is assembled.
