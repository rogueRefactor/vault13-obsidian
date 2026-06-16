# The Dynamic Nature of Objects

JavaScript objects are dynamic. Properties and methods can be added or removed after the object has been created.

```javascript
const circle = { radius: 1 };

circle.color = 'yellow';
circle.draw = function() {};

delete circle.color;
```

Even when the variable is declared with `const`, the object it references can still be modified. `const` prevents reassigning the variable to a different object; it does not freeze the object's contents.

This dynamic behavior is flexible, but it should be used deliberately. Adding and removing properties throughout a program can make object shape harder to understand.
