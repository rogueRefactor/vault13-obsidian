# Changing `this`

The value of `this` can become confusing when a callback function is nested inside a method. The outer method may have the correct `this`, while the inner regular function is called as a standalone function.

One solution is to pass a `thisArg` when the array method supports it:

```javascript
video.tags.forEach(function(tag) {
  console.log(this.title, tag);
}, this);
```

Other approaches include storing `this` in a variable, using `bind`, or using an arrow function. Arrow functions are often the cleanest because they do not define their own `this`; they use the `this` value from the surrounding scope.

```javascript
video.tags.forEach(tag => {
  console.log(this.title, tag);
});
```

Use the approach that makes the ownership of `this` obvious to the reader.
