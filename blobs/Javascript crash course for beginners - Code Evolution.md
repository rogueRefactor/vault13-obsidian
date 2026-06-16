# JavaScript Crash Course — Concise Technical Summary

## 1. Course Scope

This course introduces the **fundamentals of JavaScript** for beginners who already understand basic HTML and CSS. It focuses on the language itself rather than browser page manipulation, advanced JavaScript, or asynchronous programming. The instructor recommends coding along rather than only watching.

---

## 2. What JavaScript Is

JavaScript is a **high-level**, often **just-in-time compiled** programming language that follows the **ECMAScript specification**.

- **High-level:** easier for humans to write and understand than low-level machine-oriented languages.
    
- **Just-in-time compiled:** code is compiled while it is being executed.
    
- **ECMAScript:** the standardized specification that JavaScript implementations follow.
    

JavaScript is used across several environments:

- **Browser/front end:** adds behavior and interactivity to websites.
    
- **Server side:** Node.js allows JavaScript to run outside the browser.
    
- **Mobile and desktop applications:** JavaScript can power cross-platform applications.
    

---

## 3. Setup and Running JavaScript

### Required Tools

- A browser, such as Chrome
    
- Node.js
    
- A code editor, such as VS Code
    
- Prettier extension for automatic formatting
    

### Ways to Execute JavaScript

#### In the Browser Console

Useful for testing short snippets:

```js
console.log('Hello world');
```

#### Inside an HTML File

JavaScript can be written directly inside a `<script>` tag:

```html
<script>
  console.log('Hello from script');
</script>
```

#### Using an External JavaScript File

A cleaner approach for browser-based applications:

```html
<script src="main.js"></script>
```

```js
// main.js
console.log('Hello from main.js');
```

#### Using Node.js

For learning language fundamentals, the instructor prefers Node.js:

```bash
node main.js
```

This runs JavaScript directly in the terminal without needing a browser page.

---

## 4. Comments

Single-line comments are written using `//`.

```js
// This line is ignored by JavaScript
console.log('Hello');
```

Comments document intent and are not executed.

---

## 5. Variables: `const` and `let`

Variables store values used by a program.

```js
let age = 25;
const salary = 80000;
```

### `const`

- Must be initialized when declared.
    
- Cannot be reassigned later.
    

```js
const salary = 80000;
// salary = 90000; // Error
```

### `let`

- May be declared and reassigned.
    

```js
let score = 0;
score = 5;
```

### Recommended Rule

Use `const` by default. Use `let` only when the variable must later be assigned a different value.

---

## 6. JavaScript Data Types

JavaScript has **primitive** values and **objects**.

### Primitive Types

|Type|Meaning|Example|
|---|---|---|
|`string`|Text|`'JavaScript'`|
|`number`|Integers and decimals|`10`, `3.14`|
|`boolean`|Logical value|`true`, `false`|
|`undefined`|Value not yet assigned|`let result;`|
|`null`|Intentionally empty or unknown value|`const data = null;`|
|`bigint`|Very large integers|Mentioned, not explored deeply|
|`symbol`|Unique immutable identifiers|Mentioned, not explored deeply|

### `undefined` vs `null`

- `undefined` usually means no value has been assigned yet.
    
- `null` should be used when deliberately representing “no value” or “unknown value.”
    

```js
let result;          // undefined
const data = null;   // intentionally empty
```

### Objects

Objects store related data as key-value pairs.

```js
const person = {
  firstName: 'Bruce',
  lastName: 'Wayne',
  age: 30
};

console.log(person.firstName); // Bruce
```

Object property values may be of any type.

### Arrays

Arrays store multiple values in an ordered collection.

```js
const oddNumbers = [1, 3, 5, 7, 9];

console.log(oddNumbers[0]); // 1
console.log(oddNumbers[1]); // 3
```

Array indexing starts from `0`.

---

## 7. Dynamic Typing

JavaScript is **dynamically typed**: variables are not permanently restricted to a single data type.

```js
let value = 10;
value = 'Vishwas';
value = true;

console.log(value); // true
```

Unlike Java, the same variable can hold a number, then a string, then a boolean without a type declaration error.

---

## 8. Operators

Operators perform operations on values and variables.

### Assignment Operator

```js
let x = 10;
```

The `=` operator assigns a value.

### Arithmetic Operators

```js
let x = 10;
let y = 5;

console.log(x + y); // 15
console.log(x - y); // 5
console.log(x * y); // 50
console.log(x / y); // 2
console.log(x % y); // 0
```

Increment and decrement operators:

```js
console.log(++x); // 11
console.log(--y); // 4
```

### Comparison Operators

Comparison operations return booleans.

|Operator|Meaning|
|---|---|
|`==`|Equal after possible type conversion|
|`!=`|Not equal after possible type conversion|
|`===`|Equal value and equal type|
|`!==`|Different value or different type|
|`>`|Greater than|
|`<`|Less than|
|`>=`|Greater than or equal|
|`<=`|Less than or equal|

### Logical Operators

Logical operators combine or reverse boolean conditions.

```js
const isValidNumber = x > 8 && 8 > y;
```

|Operator|Meaning|
|---|---|
|`&&`|True only when both operands are truthy|
|`||
|`!`|Negates a boolean value|

### String Concatenation

The `+` operator joins strings.

```js
console.log('Bruce ' + 'Wayne'); // Bruce Wayne
```

Important distinction:

- With numbers, `+` performs addition.
    
- With strings, `+` performs concatenation.
    

### Ternary Operator

The ternary operator selects a value based on a condition.

```js
const result = 10 % 2 === 0 ? 'Number is even' : 'Number is odd';
```

Structure:

```js
condition ? valueIfTrue : valueIfFalse
```

---

## 9. Type Conversion and Coercion

JavaScript may convert types automatically, or the programmer may convert them explicitly.

## Implicit Conversion: Type Coercion

### `+` with a String

When one operand is a string, `+` performs concatenation:

```js
console.log(2 + '3');    // '23'
console.log(true + '3'); // 'true3'
```

### Arithmetic with Numeric Strings

For subtraction, multiplication, and division, numeric strings are converted into numbers:

```js
console.log('4' - '2'); // 2
```

### Invalid Numeric Conversion

Non-numeric strings used in numeric operations produce `NaN`:

```js
console.log('Bruce' - 'Wayne'); // NaN
```

### Boolean Numeric Behavior

- `true` behaves like `1`
    
- `false` behaves like `0`
    

```js
console.log('5' - true);  // 4
console.log('5' - false); // 5
```

### `null` and `undefined`

- In numeric operations, `null` may behave like `0`.
    
- Operations involving `undefined` often produce `NaN`.
    

```js
console.log('5' - null); // 5
console.log(5 + undefined); // NaN
```

## Explicit Conversion

### Converting to Number

```js
Number('5');      // 5
Number(false);    // 0
Number('');       // 0
parseInt('5');    // 5
parseFloat('3.14'); // 3.14
```

### Converting to String

```js
String(500);       // '500'
String(true);      // 'true'
String(null);      // 'null'
String(undefined); // 'undefined'

(500).toString();  // '500'
```

`toString()` cannot be called directly on `null` or `undefined`.

### Converting to Boolean

The following values convert to `false`:

```js
false
null
undefined
0
''
NaN
```

Most other values convert to `true`, including non-empty strings such as `' '`.

---

## 10. Equality: `==` vs `===`

JavaScript supports two forms of equality.

### Loose Equality: `==`

Allows type coercion before comparison.

```js
10 == '10'; // true
```

### Strict Equality: `===`

Compares both type and value without coercion.

```js
10 === '10'; // false
```

### Practical Rule

Prefer `===` and `!==` because they produce more predictable behavior and avoid hidden conversions.

---

## 11. Conditional Execution

Conditional statements run code only when specific conditions are satisfied.

### `if`, `else if`, and `else`

Use these when conditions involve logical checks or ranges.

```js
if (condition) {
  // runs when condition is true
} else if (anotherCondition) {
  // runs when anotherCondition is true
} else {
  // fallback
}
```

### `switch`

Use `switch` when comparing one expression against several exact values.

```js
switch (color) {
  case 'red':
    console.log('Color is red');
    break;
  case 'blue':
    console.log('Color is blue');
    break;
  case 'green':
    console.log('Color is green');
    break;
  default:
    console.log('Not a valid color');
}
```

- `case` handles a matching value.
    
- `break` prevents execution from falling into the next case.
    
- `default` handles unmatched values.
    

---

## 12. Loops

Loops repeat a block of code.

### `for` Loop

Best suited when the number of repetitions is known.

```js
for (let i = 1; i <= 5; i++) {
  console.log(i);
}
```

A `for` loop contains:

1. Initialization
    
2. Condition
    
3. Update expression
    

### `while` Loop

Checks the condition before each iteration.

```js
let i = 1;

while (i <= 5) {
  console.log(i);
  i++;
}
```

### `do...while` Loop

Runs the body once before checking the condition.

```js
let i = 6;

do {
  console.log(i);
  i++;
} while (i <= 5);
```

This prints `6` once, even though the condition is false initially.

### `for...of` Loop

Designed for iterating through collections such as arrays.

```js
const numbers = [1, 3, 5];

for (const number of numbers) {
  console.log(number);
}
```

---

## 13. Functions

Functions group reusable logic into named blocks.

### Function Declaration

```js
function add(a, b) {
  return a + b;
}

const sum = add(5, 10);
console.log(sum); // 15
```

Key terms:

- `a` and `b` are **parameters**.
    
- `5` and `10` are **arguments**.
    
- `return` sends the result back to the caller.
    

Functions improve code reuse and organization.

### Arrow Functions

Arrow functions provide a shorter syntax.

```js
const add = (a, b) => {
  return a + b;
};
```

When the function contains a single returned expression, it can be shortened:

```js
const add = (a, b) => a + b;
```

With one parameter, parentheses may be omitted:

```js
const addFive = num => num + 5;
```

Arrow functions are common in modern JavaScript codebases.

---

## 14. Scope

**Scope** determines where variables can be accessed.

### Block Scope

Variables declared with `let` or `const` inside `{}` are only accessible inside that block.

```js
if (true) {
  const name = 'Vishwas';
  console.log(name); // Works
}

// console.log(name); // ReferenceError
```

### Function Scope

Variables declared inside a function cannot be accessed outside it.

```js
function test() {
  const name = 'Batman';
  console.log(name); // Works
}

// console.log(name); // ReferenceError
```

### Global Scope

Variables declared outside blocks and functions can be accessed from inside them.

```js
const language = 'JavaScript';

function printLanguage() {
  console.log(language);
}
```

Two variables can have the same name in different scopes without referring to the same stored value.

---

## Key Takeaways

- JavaScript runs both in browsers and outside them through Node.js.
    
- Prefer `const`; use `let` when reassignment is required.
    
- JavaScript is dynamically typed and performs automatic type coercion.
    
- Use strict equality (`===`) to avoid unexpected conversions.
    
- Objects store keyed values; arrays store indexed collections.
    
- Conditionals make decisions; loops repeat code.
    
- Functions package reusable logic; arrow functions are modern shorthand.
    
- Scope controls variable visibility and prevents unintended access.
    
- This course stops at fundamental language concepts; advanced and asynchronous JavaScript are intended as later learning steps.