# Exercise: Area of a Circle

The circle object exposes radius as data and area as a computed property. A getter is appropriate because area depends on radius.

```javascript
const circle = {
  radius: 1,
  get area() {
    return Math.PI * this.radius * this.radius;
  }
};
```

The caller reads `circle.area` like a property, but the value is calculated when accessed. This keeps derived data from becoming stale when `radius` changes.
