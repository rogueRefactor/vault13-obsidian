# Object Basics

Objects group related state and behavior. A circle, for example, can be represented by its radius, location, and methods that operate on that data.

```javascript
const circle = {
  radius: 1,
  location: {
    x: 1,
    y: 1
  },
  draw: function() {
    console.log('draw');
  }
};
```

When a function is stored as a property of an object, it is called a method. The object becomes a unit that combines data and the operations related to that data.

Object-oriented style is useful when a program contains related values that should move together. Instead of passing separate variables everywhere, the object gives the concept one clear representation.
