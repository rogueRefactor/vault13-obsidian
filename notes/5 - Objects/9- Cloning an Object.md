# Cloning Objects

Cloning creates a new object with the same properties as an existing object. A simple manual approach is to copy each property.

```javascript
const another = {};
for (let key in circle) {
  another[key] = circle[key];
}
```

`Object.assign` performs the same kind of shallow copy into a target object:

```javascript
const another = Object.assign({}, circle);
```

The spread operator is a cleaner modern syntax:

```javascript
const another = { ...circle };
```

These techniques create a shallow clone. Nested objects are still shared by reference unless they are cloned separately.
