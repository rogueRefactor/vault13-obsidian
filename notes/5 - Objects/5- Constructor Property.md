# Constructor Property

Every object has a `constructor` property that references the function used to create it.

```javascript
const x = {};
console.log(x.constructor); // Object
```

Object literals are created by JavaScript through the built-in `Object` constructor. Arrays and functions likewise have their own constructors.

```javascript
const arr = [];
console.log(arr.constructor); // Array
```

This property reveals that the literal syntax is a convenient shortcut for object creation. It is not usually something application code needs to depend on, but it helps explain how JavaScript connects objects to constructor functions.
