# Dynamic Typing

JavaScript is dynamically typed. A variable does not have a permanently fixed type; the type belongs to the value currently stored in the variable.

```javascript
let name = 'Mosh';
typeof name; // 'string'

name = 30;
typeof name; // 'number'
```

This flexibility makes JavaScript easy to start with, but it also means type-related mistakes can appear at runtime. The same variable can hold different kinds of values unless the program is written carefully.

Use `typeof` to inspect the type of a value while learning or debugging. It helps connect the code you wrote with the value JavaScript is actually working with.

> [!warning]
> Dynamic typing does not mean types do not matter. It means JavaScript checks and carries them at runtime instead of locking a variable to one type at declaration.
