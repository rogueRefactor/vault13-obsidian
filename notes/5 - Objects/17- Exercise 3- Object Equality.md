# Exercise: Object Equality

Two object variables can be equal in two different senses. They may have equal properties, or they may point to the exact same object.

```javascript
function areEqual(address1, address2) {
  return address1.street === address2.street &&
    address1.city === address2.city &&
    address1.zipCode === address2.zipCode;
}

function areSame(address1, address2) {
  return address1 === address2;
}
```

`areEqual` compares content. `areSame` compares references. This distinction follows directly from objects being reference types.
