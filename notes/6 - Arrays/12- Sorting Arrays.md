# Sorting Arrays

`sort` arranges array elements in place. With strings, default sorting is often enough. With numbers or objects, provide a comparison function.

```javascript
const courses = [
  { id: 1, name: 'Node.js' },
  { id: 2, name: 'JavaScript' }
];

courses.sort((a, b) => {
  const nameA = a.name.toLowerCase();
  const nameB = b.name.toLowerCase();

  if (nameA < nameB) return -1;
  if (nameA > nameB) return 1;
  return 0;
});
```

The comparison function returns a negative value when `a` should come before `b`, a positive value when `a` should come after `b`, and `0` when their order is unchanged.
