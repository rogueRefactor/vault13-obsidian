# Exercise: Address Object

The address exercise represents related address fields as one object. Street, city, and zip code describe the same concept, so grouping them improves clarity.

```javascript
const address = {
  street: 'a',
  city: 'b',
  zipCode: 'c'
};

function showAddress(address) {
  for (let key in address) {
    console.log(key, address[key]);
  }
}
```

The display function uses `for...in` because it needs to enumerate object properties dynamically.
