# Variables

A variable gives a name to a value so the program can refer to it later. Instead of repeating a literal value everywhere, store it once and use the variable name.

```javascript
let name = 'Mosh';
console.log(name);
```

`let` declares a variable whose value may change. The variable name should describe the value it represents, because names become the main way code communicates intent to a reader.

JavaScript variable names follow normal identifier rules: they cannot be reserved keywords, cannot start with a number, and should avoid spaces or hyphens. Use meaningful camelCase names when a name contains multiple words:

```javascript
let firstName = 'Mosh';
```

The value assigned to a variable can be replaced later. That mutability is useful, but it also means a reader must track how the value changes over time.
