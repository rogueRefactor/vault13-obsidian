# Exercise: Factory and Constructor Functions

The exercise builds the same address object using both object-creation styles.

```javascript
function createAddress(street, city, zipCode) {
  return { street, city, zipCode };
}

function Address(street, city, zipCode) {
  this.street = street;
  this.city = city;
  this.zipCode = zipCode;
}
```

The factory returns an object explicitly. The constructor assigns properties to `this` and is intended to be called with `new`. Both produce an object with the same data, but they teach different creation patterns.
