# Advanced JavaScript Crash Course — Summary

## Course Scope

The course continues from JavaScript fundamentals and focuses on concepts commonly required in frontend development and interviews:

- Nested function scope and lexical scoping
    
- Closures
    
- Function currying
    
- The `this` keyword
    
- Prototypes and prototypal inheritance
    
- Classes
    
- Iterables and iterators
    
- Generators
    

Asynchronous JavaScript is intentionally deferred to a later course.

---

## 1. Nested Function Scope and Lexical Scoping

### Core idea

A nested function can access:

- Variables declared inside itself
    
- Variables declared in its outer function
    
- Variables declared in the global scope
    

JavaScript resolves variables by searching outward from where the function was defined:

```js
const a = 10;

function outer() {
  const b = 20;

  function inner() {
    const c = 30;
    console.log(a, b, c);
  }

  inner();
}

outer();
```

**Output:**

```text
10 20 30
```

### Mental model

When `inner()` tries to access a variable:

1. JavaScript checks `inner`'s local scope.
    
2. If not found, it checks `outer`'s scope.
    
3. If still not found, it checks the global scope.
    

This outward lookup behavior is called **lexical scoping**.

### Key takeaway

A function’s accessible variables are determined by **where the function is written**, not by where it is later called.

---

## 2. Closures

### Definition

A **closure** is a function together with access to the surrounding variables that existed when the function was created.

The course demonstrates this using a counter:

```js
function outer() {
  let counter = 0;

  function inner() {
    counter++;
    console.log(counter);
  }

  return inner;
}

const fn = outer();

fn();
fn();
```

**Output:**

```text
1
2
```

### Why this happens

`outer()` finishes execution after returning `inner`, but the returned function still retains access to `counter`.

Conceptually:

```text
fn = inner function + preserved counter variable
```

Each call to `fn()` updates the same preserved `counter`.

### Without returning the inner function

Calling `outer()` twice creates two independent `counter` variables:

```js
function outer() {
  let counter = 0;

  function inner() {
    counter++;
    console.log(counter);
  }

  inner();
}

outer();
outer();
```

**Output:**

```text
1
1
```

### Key takeaway

Closures allow functions to preserve and modify state between executions, even after the outer function has returned.

> Precise note: closures are created when functions are created; returning a nested function is simply the easiest way to observe the retained outer state.

---

## 3. Function Currying

### Definition

**Currying** transforms a function that accepts multiple arguments into a sequence of functions that each accept one argument.

```js
sum(a, b, c)
```

becomes:

```js
curriedSum(a)(b)(c)
```

### Example

Normal function:

```js
function sum(a, b, c) {
  return a + b + c;
}

console.log(sum(2, 3, 5));
```

**Output:**

```text
10
```

Curried version:

```js
function curry(fn) {
  return function (a) {
    return function (b) {
      return function (c) {
        return fn(a, b, c);
      };
    };
  };
}

const curriedSum = curry(sum);

console.log(curriedSum(2)(3)(5));
```

**Output:**

```text
10
```

### How to read chained calls

```js
const add2 = curriedSum(2);
const add3 = add2(3);
const result = add3(5);

console.log(result);
```

Each call receives one argument and returns the next function until enough arguments exist to compute the result.

### Why currying matters

Currying helps create reusable partially configured functions. For example, a logging function could preselect a log level such as `info` or `error`, while accepting the message later.

### Key takeaway

Currying does not immediately execute the original multi-argument function. It restructures invocation into smaller reusable function calls.

---

## 4. The `this` Keyword

### Core idea

Inside a regular JavaScript function, the value of `this` is generally determined by **how the function is called**.

The course describes four binding rules.

---

### 4.1 Implicit Binding

When a method is called through an object, `this` refers to the object on the left side of the dot.

```js
const person = {
  name: "Vishwas",
  sayMyName() {
    console.log(`My name is ${this.name}`);
  }
};

person.sayMyName();
```

**Output:**

```text
My name is Vishwas
```

Here:

```text
this === person
```

---

### 4.2 Explicit Binding

A function can be called with an explicitly supplied `this` value using `call()`.

```js
function sayMyName() {
  console.log(`My name is ${this.name}`);
}

const person = {
  name: "Vishwas"
};

sayMyName.call(person);
```

**Output:**

```text
My name is Vishwas
```

Here, the first argument to `call()` becomes `this`.

---

### 4.3 `new` Binding

When a function is invoked using `new`, JavaScript creates a new object and binds `this` to that object.

```js
function Person(name) {
  this.name = name;
}

const p1 = new Person("Vishwas");
const p2 = new Person("Batman");

console.log(p1.name);
console.log(p2.name);
```

**Output:**

```text
Vishwas
Batman
```

A function used with `new` is called a **constructor function**.

---

### 4.4 Default Binding

When a regular function is called without an object, `call()`, or `new`, default binding applies.

```js
function sayMyName() {
  console.log(this.name);
}

sayMyName();
```

The exact result depends on runtime mode and environment:

- In non-strict browser script code, `this` may refer to the global object.
    
- In strict mode, `this` is `undefined`.
    
- Node.js module behavior is not identical to browser global-scope behavior.
    

### Binding Priority

When multiple rules could apply, the course gives this order:

```text
new binding > explicit binding > implicit binding > default binding
```

### Key takeaway

Do not determine `this` by looking only at the function definition. Look at the call site.

---

## 5. Prototypes

### Problem being solved

Suppose a constructor creates many `Person` objects:

```js
function Person(firstName, lastName) {
  this.firstName = firstName;
  this.lastName = lastName;
}
```

Adding a method only to one object does not make it available on other instances:

```js
const p1 = new Person("Bruce", "Wayne");
const p2 = new Person("Clark", "Kent");

p1.getFullName = function () {
  return `${this.firstName} ${this.lastName}`;
};

console.log(p1.getFullName()); // works
console.log(p2.getFullName()); // error
```

### Prototype-based sharing

Every constructor function has a `prototype` object. Methods placed on that prototype become available to all instances created with the constructor.

```js
Person.prototype.getFullName = function () {
  return `${this.firstName} ${this.lastName}`;
};

console.log(p1.getFullName());
console.log(p2.getFullName());
```

**Output:**

```text
Bruce Wayne
Clark Kent
```

### Key takeaway

Use prototypes to define behavior once and share it across all instances of a constructor.

---

## 6. Prototypal Inheritance

### Core idea

JavaScript inheritance works through objects delegating property or method lookup to other objects through the prototype chain.

The course builds a `SuperHero` type that should inherit `Person` behavior.

### Inheriting instance properties

```js
function Person(firstName, lastName) {
  this.firstName = firstName;
  this.lastName = lastName;
}

function SuperHero(firstName, lastName) {
  Person.call(this, firstName, lastName);
  this.isSuperHero = true;
}
```

`Person.call(this, ...)` executes `Person` with the newly created `SuperHero` object as `this`, copying the name properties onto it.

### Inheriting prototype methods

```js
Person.prototype.getFullName = function () {
  return `${this.firstName} ${this.lastName}`;
};

SuperHero.prototype = Object.create(Person.prototype);

SuperHero.prototype.fightCrime = function () {
  console.log("Fighting crime");
};

SuperHero.prototype.constructor = SuperHero;
```

Now:

```js
const batman = new SuperHero("Bruce", "Wayne");

console.log(batman.getFullName());
batman.fightCrime();
```

**Output:**

```text
Bruce Wayne
Fighting crime
```

### What `Object.create(Person.prototype)` does

It places `Person.prototype` in the prototype chain of `SuperHero` instances.

When JavaScript evaluates:

```js
batman.getFullName()
```

it searches:

```text
batman
→ SuperHero.prototype
→ Person.prototype
```

and finds `getFullName()` on `Person.prototype`.

### Key takeaway

Prototypal inheritance combines:

- Constructor reuse for instance properties: `Person.call(this, ...)`
    
- Prototype chaining for shared methods: `Object.create(Person.prototype)`
    

---

## 7. Classes

### Core idea

JavaScript classes provide cleaner syntax over the existing prototype-based inheritance model. They do **not** create a separate Java-style inheritance system.

### Rewriting `Person` as a class

```js
class Person {
  constructor(firstName, lastName) {
    this.firstName = firstName;
    this.lastName = lastName;
  }

  getFullName() {
    return `${this.firstName} ${this.lastName}`;
  }
}

const p1 = new Person("Bruce", "Wayne");

console.log(p1.getFullName());
```

**Output:**

```text
Bruce Wayne
```

### Inheritance with `extends` and `super`

```js
class SuperHero extends Person {
  constructor(firstName, lastName) {
    super(firstName, lastName);
    this.isSuperHero = true;
  }

  fightCrime() {
    console.log("Fighting crime");
  }
}

const batman = new SuperHero("Bruce", "Wayne");

console.log(batman.getFullName());
batman.fightCrime();
```

**Output:**

```text
Bruce Wayne
Fighting crime
```

### Roles of the keywords

|Keyword|Purpose|
|---|---|
|`class`|Cleaner syntax for defining constructor-backed objects and methods|
|`constructor`|Initializes instance properties|
|`extends`|Establishes inheritance between classes|
|`super(...)`|Calls the parent constructor|

### Key takeaway

Classes make JavaScript inheritance easier to write and read, while still operating through prototypes internally.

---

## 8. Iterables and Iterators

### Motivation

Traditional loops require manually tracking positions and accessing elements. ES2015 introduced iterable and iterator protocols so collections can expose values in a uniform way.

Built-in iterables include:

- Strings
    
- Arrays
    
- Maps
    
- Sets
    

These can be consumed using `for...of`.

```js
for (const value of ["a", "b", "c"]) {
  console.log(value);
}
```

**Output:**

```text
a
b
c
```

---

### Iterable Protocol

An object is **iterable** when it defines a method at:

```js
Symbol.iterator
```

That method must return an iterator.

---

### Iterator Protocol

An object is an **iterator** when it exposes a `next()` method.

Each call to `next()` returns:

```js
{
  value: currentValue,
  done: boolean
}
```

- `value` is the current item.
    
- `done: false` means values remain.
    
- `done: true` means iteration has finished.
    

### Custom Iterable Example

```js
const obj = {
  [Symbol.iterator]() {
    let step = 0;

    return {
      next() {
        step++;

        if (step === 1) {
          return { value: "Hello", done: false };
        }

        if (step === 2) {
          return { value: "World", done: false };
        }

        return { value: undefined, done: true };
      }
    };
  }
};

for (const word of obj) {
  console.log(word);
}
```

**Output:**

```text
Hello
World
```

### Key takeaway

An iterable defines how iteration begins; an iterator defines how values are produced one at a time. `for...of` uses both protocols automatically.

---

## 9. Generators

### Problem being solved

Writing custom iterators manually requires:

- Implementing `Symbol.iterator`
    
- Implementing `next()`
    
- Returning `{ value, done }` objects
    
- Managing iteration state manually
    

Generators provide a shorter way to define custom iterative behavior.

### Generator Function Syntax

A generator function uses `function*`:

```js
function* generateWords() {
  yield "Hello";
  yield "World";
}
```

### `yield`

`yield` pauses generator execution and produces a value. The next iteration resumes from the point after the previous `yield`.

Unlike a normal function, which generally runs until it returns or throws, a generator can pause and continue.

### Using a Generator

Calling a generator function returns a **generator object**, which is already an iterator.

```js
function* generateWords() {
  yield "Hello";
  yield "World";
}

const words = generateWords();

for (const word of words) {
  console.log(word);
}
```

**Output:**

```text
Hello
World
```

### Why generators are useful

Generators avoid manual work:

- No explicit `Symbol.iterator` setup
    
- No explicit `next()` implementation
    
- No manual `{ value, done }` construction
    
- No separate variable to track iteration progress
    

### Key takeaway

Generators are special functions that simplify writing iterators by pausing execution at `yield` expressions and resuming later.

---

## Overall Concept Map

```text
Lexical Scope
    ↓
Closures preserve outer variables
    ↓
Currying uses nested functions and retained arguments

this
    ↓
Function behavior depends on invocation context

Constructor Functions + Prototype
    ↓
Shared methods and prototypal inheritance
    ↓
class / extends / super provide cleaner syntax

Iterable Protocol + Iterator Protocol
    ↓
Uniform iteration with for...of
    ↓
Generators simplify custom iterators
```

## Final Takeaways

- JavaScript resolves nested variables through lexical scope.
    
- Closures let a function retain access to outer state after the outer function completes.
    
- Currying restructures multi-argument functions into reusable single-argument stages.
    
- `this` depends on the invocation style of a regular function.
    
- Prototypes allow methods to be shared and inherited across objects.
    
- Classes are cleaner syntax over JavaScript’s prototype system.
    
- Iterables expose values through `Symbol.iterator`; iterators produce values through `next()`.
    
- Generators provide a concise, pause-and-resume mechanism for producing iteration sequences.