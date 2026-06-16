# Ternary Operator

The ternary operator chooses between two expressions based on a condition. It is a compact alternative to a simple `if...else` that assigns or returns one of two values.

```javascript
let points = 110;
let type = points > 100 ? 'gold' : 'silver';
```

If the condition before `?` is true, the first expression is chosen. Otherwise the expression after `:` is chosen.

Use the ternary operator when the decision is small and expression-like. If each branch needs multiple statements or complex logic, an `if...else` is usually clearer.
