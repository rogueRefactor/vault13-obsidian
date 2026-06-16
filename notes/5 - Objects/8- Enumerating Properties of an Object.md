# Enumerating Object Properties

Object properties can be enumerated when a program needs to inspect keys and values dynamically.

```javascript
const circle = {
  radius: 1,
  draw() {}
};

for (let key in circle) {
  console.log(key, circle[key]);
}
```

`for...in` gives property names. Bracket notation reads the corresponding value because the key is stored in a variable.

`Object.keys` returns an array of keys:

```javascript
const keys = Object.keys(circle);
```

The `in` operator checks whether a property exists:

```javascript
if ('radius' in circle) console.log('yes');
```

Use enumeration when object structure is not fixed at the point where the code is written.
