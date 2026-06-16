# Objects

An object groups related values together. Instead of storing separate variables for every property of a thing, an object represents that thing as a collection of named properties.

```javascript
let person = {
  name: 'Mosh',
  age: 30
};
```

Each property has a key and a value. The object above keeps `name` and `age` together because they describe the same person.

Properties can be read or changed using dot notation:

```javascript
person.name = 'John';
```

Bracket notation is useful when the property name is chosen dynamically:

```javascript
let selection = 'name';
person[selection] = 'Mary';
```

Dot notation is cleaner when the property is known directly. Bracket notation is more flexible when the property name is stored in a variable or is not a valid dot-notation identifier.
