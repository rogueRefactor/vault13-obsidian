# Getters and Setters

Getters and setters expose object behavior through property-like syntax. A getter computes or returns a value; a setter controls how a value is assigned.

```javascript
const person = {
  firstName: 'Mosh',
  lastName: 'Hamedani',
  get fullName() {
    return `${this.firstName} ${this.lastName}`;
  },
  set fullName(value) {
    const parts = value.split(' ');
    this.firstName = parts[0];
    this.lastName = parts[1];
  }
};

person.fullName = 'John Smith';
```

The caller uses `fullName` like a property, while the object controls the logic behind reading and writing it. This is useful when a value is derived from other properties or assignment requires validation.
