# Arrow Functions

Arrow functions provide a shorter syntax for function expressions, especially callbacks.

```javascript
const course = courses.find(course => course.name === 'a');
```

When there is one parameter, parentheses may be omitted. When the function body is a single expression, braces and `return` may be omitted. The expression result becomes the return value.

Arrow functions are useful when the function is small and passed directly to another method. They keep attention on the predicate or transformation instead of on boilerplate syntax.
