# Operator Precedence

Operator precedence decides which operation is evaluated first when an expression contains multiple operators.

```javascript
let x = 2 + 3 * 4;
```

Multiplication has higher precedence than addition, so the result is `14`, not `20`.

Parentheses make the intended grouping explicit:

```javascript
let x = (2 + 3) * 4;
```

Even when precedence rules would produce the correct result, parentheses can improve readability. The goal is not to memorize every precedence rule, but to write expressions that are clear to a reader.
