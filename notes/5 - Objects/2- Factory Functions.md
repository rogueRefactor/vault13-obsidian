# Factory Functions

A factory function creates and returns an object. It is useful when the same object shape needs to be produced more than once.

```javascript
function createCircle(radius) {
  return {
    radius,
    draw() {
      console.log('draw');
    }
  };
}

const circle = createCircle(1);
```

The function hides the object construction details behind a meaningful name. The shorthand `radius` property means `radius: radius`, and the method syntax is a cleaner way to define a function property.

A factory function is called like an ordinary function and returns a new object explicitly.
