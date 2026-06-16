# Value Types vs Reference Types

JavaScript values fall into two practical categories: primitives and objects. Primitives include numbers, strings, booleans, symbols, `undefined`, and `null`. Objects include plain objects, arrays, and functions.

Primitive values are copied by value:

```javascript
let x = 10;
let y = x;
x = 20;

console.log(x); // 20
console.log(y); // 10
```

Objects are copied by reference. The variable holds a reference to the object, so copying the variable copies the reference, not the object itself.

```javascript
let x = { value: 10 };
let y = x;
x.value = 20;

console.log(y.value); // 20
```

The same distinction appears when values are passed to functions. A primitive parameter receives a copy of the value. An object parameter receives a copy of the reference, so the function can modify the object both variables point to.
