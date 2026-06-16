# Arguments

JavaScript functions do not require the number of supplied arguments to match the number of declared parameters. Missing arguments become `undefined`, and extra arguments are still available through the `arguments` object in regular functions.

```javascript
function sum() {
  let total = 0;
  for (let value of arguments) {
    total += value;
  }
  return total;
}

sum(1, 2, 3, 4); // 10
```

`arguments` is array-like and iterable, but it is not a real array. It is mainly useful for understanding older JavaScript patterns. Modern code usually prefers rest parameters.
