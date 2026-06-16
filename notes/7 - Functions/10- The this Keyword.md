# The `this` Keyword

`this` refers to the object that is executing the current function. The simplest rule is based on how the function is called.

If a function is called as a method of an object, `this` refers to that object:

```javascript
const video = {
  title: 'a',
  play() {
    console.log(this);
  }
};

video.play();
```

If a regular function is called by itself, `this` refers to the global object in non-strict mode, or `undefined` in strict mode.

Constructor functions are another case: when called with `new`, `this` refers to the new object being created.

The important mental model is call-site ownership. Do not ask where the function was written; ask how it is being called.
