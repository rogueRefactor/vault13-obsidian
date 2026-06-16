# Exercise: String Properties

The function displays only the string properties of an object. Iteration finds each key, and `typeof` filters values by type.

```javascript
function showProperties(obj) {
  for (let key in obj) {
    if (typeof obj[key] === 'string') {
      console.log(key, obj[key]);
    }
  }
}
```

`for...in` is appropriate because the task is about object properties. Bracket notation is required because the property name is held in the variable `key`.
