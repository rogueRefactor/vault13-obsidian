# Local Scope vs Global Scope

Scope determines where a variable is accessible. A variable declared inside a block or function is local to that area.

```javascript
function start() {
  const message = 'hi';
}

console.log(message); // error
```

A variable declared outside functions is global and can be accessed from many places.

Local variables are preferred because they reduce accidental interference. If two functions each declare a local variable with the same name, those variables are separate.

> [!warning]
> Avoid unnecessary global variables. They stay accessible for too much of the program and can be changed from places that are hard to track.
