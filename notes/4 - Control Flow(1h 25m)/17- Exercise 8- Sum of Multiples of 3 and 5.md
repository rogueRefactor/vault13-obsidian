# Exercise: Sum of Multiples of 3 and 5

The exercise sums all numbers up to a limit that are divisible by `3` or `5`. Divisibility is tested with the remainder operator.

```javascript
function sum(limit) {
  let total = 0;

  for (let i = 0; i <= limit; i++) {
    if (i % 3 === 0 || i % 5 === 0) {
      total += i;
    }
  }

  return total;
}
```

The loop generates candidates. The condition selects the valid ones. The accumulator stores the running result.
