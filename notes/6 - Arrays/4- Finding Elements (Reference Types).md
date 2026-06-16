# Finding Reference Elements in Arrays

Searching arrays of objects requires a predicate function because objects are compared by reference, not by matching property values.

```javascript
const courses = [
  { id: 1, name: 'a' },
  { id: 2, name: 'b' }
];

const course = courses.find(function(course) {
  return course.name === 'a';
});
```

`find` returns the first element that satisfies the predicate. `findIndex` returns its index instead.

A newly written object literal with the same properties is still a different object, so `includes({ id: 1, name: 'a' })` will not find the existing object.
