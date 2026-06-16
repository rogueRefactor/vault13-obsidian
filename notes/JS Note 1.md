# JavaScript Crash Course 2021 — Core Notes

## Scope of the Video

This video introduces JavaScript fundamentals for beginners. It covers the development environment, variables, primitive and object data types, operators, control flow, loops, and functions. It does **not** substantially cover DOM manipulation, events, asynchronous JavaScript, APIs, Node.js, or application development; those are positioned as future learning paths.

---

## 1. Course Approach

The instructor presents JavaScript as a language used for both:

- **Front-end development** in the browser.
    
- **Back-end development** through Node.js.
    

Recommended learning workflow:

- Write the code while watching rather than passively consuming lectures.
    
- Attempt exercises before looking at solutions.
    
- Use experimentation and mistakes as part of learning.
    
- Practise each concept in small files before moving to larger projects.
    

---

## 2. Development Environment

### Tools Used

- **Browser:** Google Chrome, mainly for its Developer Tools.
    
- **Editor:** Visual Studio Code.
    
- **VS Code extensions:**
    
    - One Dark Pro for editor appearance.
        
    - Live Server for automatic browser reload while editing files.
        

### Browser Console

JavaScript can be executed directly inside the browser console.

```js
console.log("Hello World");
```

Output:

```text
Hello World
```

`console.log()` prints a value to the browser console and is used throughout the course to inspect program behaviour.

---

## 3. Basic JavaScript Project Setup

A minimal browser-based JavaScript project uses two files:

```text
project-folder/
├── index.html
└── script.js
```

### `script.js`

```js
console.log("Hello World");
```

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>JavaScript App</title>
  </head>
  <body>
    <script src="script.js"></script>
  </body>
</html>
```

### Execution Flow

1. The browser loads `index.html`.
    
2. The `<script>` tag tells the browser to load `script.js`.
    
3. The JavaScript file executes.
    
4. Output appears in the browser console.
    

Using Live Server lets the page refresh automatically after saving changes.

---

# JavaScript Fundamentals

## 4. Variables

A variable stores a value so that it can be referenced and reused later.

```js
const message = "Welcome to variables";

console.log(message);
```

Output:

```text
Welcome to variables
```

### Declaring Variables

JavaScript provides three declaration keywords:

|Keyword|Meaning|Typical Use|
|---|---|---|
|`var`|Older declaration style|Avoid in modern code unless needed|
|`let`|Reassignable variable|Use when the value will change|
|`const`|Non-reassignable binding|Use when the binding should remain the same|

```js
let greeting = "Hello";
greeting = "Hi";

console.log(greeting);
```

Output:

```text
Hi
```

```js
const greeting = "Hello";
greeting = "Hi"; // Error
```

A `const` variable cannot be reassigned after declaration.

### Practical Rule

Prefer:

```js
const value = ...;
```

Use `let` only when reassignment is necessary:

```js
let count = 0;
count = count + 1;
```

---

## 5. Variable Naming Rules

Variable names are also called **identifiers**.

### Valid Names

```js
const name = "John";
const _name = "John";
const $name = "John";
const userName2 = "John";
```

### Invalid Names

```js
const 2name = "John";     // Cannot begin with a digit
const user-name = "John"; // Hyphen is not allowed
const let = "John";       // Reserved keyword
```

### Rules

- Names cannot redeclare another `let` or `const` variable in the same scope.
    
- Names cannot be reserved JavaScript keywords such as `let`, `const`, `var`, or `function`.
    
- The first character may be a letter, `_`, or `$`.
    
- Later characters may also include digits.
    

---

## 6. Semicolons and Comments

### Semicolons

The course uses semicolons at the end of statements:

```js
const name = "John";
console.log(name);
```

JavaScript can insert semicolons automatically in many cases, but explicit semicolons reduce ambiguity.

### Single-Line Comments

```js
// This is a single-line comment
const name = "John";
```

### Multi-Line Comments

```js
/*
  This is a
  multi-line comment.
*/
const name = "John";
```

Comments document code and are not executed.

---

# Data Types

## 7. Primitive and Complex Values

The course divides JavaScript values into:

### Primitive Values

- `string`
    
- `number`
    
- `boolean`
    
- `null`
    
- `undefined`
    
- `symbol`
    

### Complex Values

- `object`
    

Arrays and dates are also objects in JavaScript.

---

## 8. Strings

A string represents text.

```js
const message = "Hello World";
```

JavaScript supports three forms of string literals:

```js
const single = 'Hello';
const double = "Hello";
const template = `Hello`;
```

Single and double quotes behave similarly. Backticks create **template literals**, which allow expressions and variables to be embedded inside strings.

```js
const name = "John";
const message = `Hello, ${name}!`;

console.log(message);
```

Output:

```text
Hello, John!
```

Template literals are useful when building dynamic text.

```js
const a = 2;
const b = 2;

console.log(`The result is ${a + b}`);
```

Output:

```text
The result is 4
```

---

## 9. Numbers

JavaScript uses a single `number` type for both whole numbers and decimals.

```js
const wholeNumber = 5;
const decimalNumber = 0.5;
```

Unlike Java, JavaScript does not separately declare `int`, `double`, or `float` variables.

### Basic Arithmetic

```js
const firstNumber = 5;
const secondNumber = 10;

console.log(firstNumber + secondNumber);
console.log(firstNumber - secondNumber);
console.log(firstNumber * secondNumber);
console.log(firstNumber / secondNumber);
```

Output:

```text
15
-5
50
0.5
```

### `NaN`

`NaN` means **Not a Number**. It results from an invalid numeric operation.

```js
const result = "hello" / 10;

console.log(result);
```

Output:

```text
NaN
```

Important JavaScript quirk:

```js
console.log(typeof NaN);
```

Output:

```text
number
```

`NaN` represents an invalid numeric result, but its type is still `number`.

---

## 10. Booleans

A boolean has only two possible values:

```js
true
false
```

Booleans represent logical decisions.

```js
const isAdult = true;
const hasPermission = false;
```

Comparisons produce boolean values:

```js
console.log(18 >= 18);
console.log(10 > 20);
```

Output:

```text
true
false
```

Booleans become important in conditions and loops.

---

## 11. `null` and `undefined`

Both represent absence of a meaningful value, but they are used differently.

### `undefined`

A variable is `undefined` when it has been declared but not assigned a value.

```js
let age;

console.log(age);
```

Output:

```text
undefined
```

### `null`

`null` is intentionally assigned when a value is currently empty or unknown.

```js
let age = null;

// Later, after receiving user input:
age = 20;
```

### Mental Model

|Value|Meaning|
|---|---|
|`undefined`|No value has been assigned yet|
|`null`|A value was intentionally set to “empty” or “unknown”|

### JavaScript Quirk

```js
console.log(typeof null);
```

Output:

```text
object
```

Although `null` is treated conceptually as a primitive value, `typeof null` returns `"object"` because of a historical JavaScript behaviour.

---

## 12. Objects

Objects group related data into a single value.

Without an object:

```js
const name = "John";
const age = 25;
```

Using an object:

```js
const person = {
  name: "John",
  age: 25
};
```

Each entry consists of a **key** and a **value**.

### Accessing Properties

```js
console.log(person.name);
console.log(person.age);
```

Output:

```text
John
25
```

Objects can contain values of different types:

```js
const person = {
  name: "John",
  age: 25,
  isStudent: false
};
```

### Arrays Are Objects

Arrays store ordered collections of values.

```js
const numbers = [1, 2, 3, 4];

console.log(numbers[0]);
```

Output:

```text
1
```

Array indexes begin at `0`.

### Dates Are Objects

```js
const date = new Date();

console.log(typeof date);
```

Output:

```text
object
```

---

## 13. Dynamic Typing

JavaScript is **dynamically typed**.

A variable may hold values of different types at different moments:

```js
let value = "Hello";
console.log(typeof value);

value = 5;
console.log(typeof value);

value = true;
console.log(typeof value);
```

Output:

```text
string
number
boolean
```

In a statically typed language such as Java, a declared variable type constrains what values may be assigned to it. JavaScript determines the type from the current value instead.

---

# Operators and Equality

## 14. Arithmetic Operators

Arithmetic operators perform calculations.

|Operator|Meaning|
|---|---|
|`+`|Addition|
|`-`|Subtraction|
|`*`|Multiplication|
|`/`|Division|
|`%`|Remainder|
|`**`|Exponentiation|

```js
console.log(10 + 5);
console.log(10 % 3);
console.log(2 ** 3);
```

Output:

```text
15
1
8
```

---

## 15. Comparison Operators

Comparison operators compare values and always produce a boolean.

|Operator|Meaning|
|---|---|
|`>`|Greater than|
|`<`|Less than|
|`>=`|Greater than or equal to|
|`<=`|Less than or equal to|
|`===`|Strict equality|
|`!==`|Strict inequality|

```js
const a = 5;
const b = 10;

console.log(a > b);
console.log(a <= b);
console.log(a !== b);
```

Output:

```text
false
true
true
```

---

## 16. Strict vs Loose Equality

JavaScript has two kinds of equality comparison.

### Loose Equality: `==`

Loose equality may convert values before comparing them.

```js
console.log(5 == "5");
```

Output:

```text
true
```

### Strict Equality: `===`

Strict equality compares both value and type.

```js
console.log(5 === "5");
```

Output:

```text
false
```

### Recommended Rule

Use strict equality by default:

```js
value === expectedValue
value !== expectedValue
```

This avoids unpredictable behaviour caused by automatic type conversion.

---

## 17. Logical Operators

Logical operators combine or invert boolean values.

### AND: `&&`

Returns `true` only when all operands are true.

```js
console.log(true && true);
console.log(true && false);
```

Output:

```text
true
false
```

### OR: `||`

Returns `true` when at least one operand is true.

```js
console.log(false || true);
console.log(false || false);
```

Output:

```text
true
false
```

### NOT: `!`

Reverses a boolean value.

```js
console.log(!true);
console.log(!false);
```

Output:

```text
false
true
```

---

# Logic and Control Flow

## 18. `if`, `else if`, and `else`

Conditions allow code to behave differently depending on data.

```js
const age = 18;

if (age > 18) {
  console.log("You may enter");
} else if (age === 18) {
  console.log("You just turned 18");
} else {
  console.log("Grow up");
}
```

Output:

```text
You just turned 18
```

### Execution Model

- `if` checks the first condition.
    
- `else if` checks another condition only when previous conditions fail.
    
- `else` runs when none of the earlier conditions are true.
    

The course introduces switch statements, ternary operators, and truthy/falsy values as part of the broader control-flow topic, but the supplied lesson primarily demonstrates `if / else if / else`.

---

## 19. Loops

Loops repeat code without manually duplicating statements.

Instead of:

```js
console.log(0);
console.log(1);
console.log(2);
console.log(3);
```

Use a loop.

### `while` Loop

A `while` loop executes while its condition remains true.

```js
let i = 0;

while (i < 4) {
  console.log(i);
  i++;
}
```

Output:

```text
0
1
2
3
```

A loop must eventually make its condition false. Otherwise, it becomes an **infinite loop**.

```js
let i = 0;

while (i < 4) {
  console.log(i);
  // Missing i++
}
```

This repeatedly prints `0` and may freeze the page.

### `for` Loop

A `for` loop is commonly used when the number of repetitions is known.

```js
for (let i = 0; i < 4; i++) {
  console.log(i);
}
```

Output:

```text
0
1
2
3
```

A `for` loop contains:

```js
for (initialization; condition; update) {
  // repeated code
}
```

|Part|Purpose|
|---|---|
|Initialization|Runs once before the loop starts|
|Condition|Checked before each iteration|
|Update|Runs after each iteration|

### Core Takeaway: Avoid Repetition

When the same code is repeated and only a small value changes, use a loop. This reflects the **DRY** principle: **Do Not Repeat Yourself**.

---

# Functions

## 20. What Is a Function?

A function is a reusable block of code designed to perform a task.

`console.log()` is an example of a built-in JavaScript function:

```js
console.log("Hello");
```

A custom function can be created to reuse your own logic.

---

## 21. Declaring and Calling Functions

### Function Declaration

```js
function square(number) {
  return number * number;
}
```

Declaring a function defines its behaviour, but does not execute it.

### Function Call / Invocation

```js
const result = square(5);

console.log(result);
```

Output:

```text
25
```

A function runs only when it is called.

---

## 22. Parameters and Arguments

Parameters are names declared in the function definition.

```js
function greet(name) {
  console.log(`Hi, ${name}`);
}
```

Arguments are the actual values passed when calling it.

```js
greet("Joe");
greet("Jane");
```

Output:

```text
Hi, Joe
Hi, Jane
```

Functions avoid repeatedly writing the same logic for different input values.

---

## 23. Return Values

Every JavaScript function returns a value.

When no return value is specified, it returns `undefined`.

```js
function greet(name) {
  console.log(`Hi, ${name}`);
}

const result = greet("John");

console.log(result);
```

Output:

```text
Hi, John
undefined
```

### Returning a Value

```js
function add(a, b) {
  return a + b;
}

const sum = add(2, 2);

console.log(sum);
```

Output:

```text
4
```

### `return` Ends Function Execution

Once a function reaches `return`, remaining statements inside that function are not executed.

```js
function check() {
  console.log(1);
  return true;
  console.log(2);
}

check();
```

Output:

```text
1
```

---

## 24. Ways to Define Functions

### Function Declaration

```js
function square(number) {
  return number * number;
}
```

### Function Expression

```js
const square = function (number) {
  return number * number;
};
```

### Arrow Function

```js
const square = (number) => {
  return number * number;
};
```

Arrow functions provide a shorter modern syntax.

```js
const add = (a, b) => a + b;

console.log(add(2, 3));
```

Output:

```text
5
```

### Important Distinction

Arrow functions do not create their own `this` value. That difference matters later when working with objects, methods, event handlers, and classes.

---

# Key Takeaways

- JavaScript executes in the browser through a linked `.js` file or directly in DevTools.
    
- Use `const` by default and `let` when reassignment is required.
    
- JavaScript values include primitives and objects; arrays and dates are objects.
    
- JavaScript is dynamically typed, so a variable may hold different kinds of values over time.
    
- Prefer `===` and `!==` over loose equality.
    
- Conditions choose which code runs; loops repeat code efficiently.
    
- Functions package reusable behaviour, accept inputs, and may return outputs.
    
- Arrow functions are concise, but their handling of `this` differs from regular functions.
    
- The video builds language fundamentals rather than teaching full web application development.
    

## Corrections to Keep in Your Notes

A few teaching statements in the transcript are simplified:

- Prefer **`const` by default**, not `let`; switch to `let` only when reassignment is needed.
    
- Arrow functions are common, but they are not universally better than regular functions. Use the form that matches the required `this`, hoisting, and method behaviour.
    
- `null` is conceptually an intentional empty value; `typeof null === "object"` is a historical language quirk, not evidence that `null` is practically used like an object.