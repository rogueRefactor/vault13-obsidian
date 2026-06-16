# For...in

`for...in` iterates over the enumerable property keys of an object.

```javascript
const person = {
  name: 'Mosh',
  age: 30
};

for (let key in person) {
  console.log(key, person[key]);
}
```

The loop variable receives the property name, not the property value. Bracket notation is used to access the value because the key is stored in a variable.

Although `for...in` can also iterate array indexes, arrays are usually better handled with `for...of` or array methods. Use `for...in` primarily for object properties.
