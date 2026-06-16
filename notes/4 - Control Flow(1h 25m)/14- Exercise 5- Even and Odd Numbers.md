# Exercise: Even and Odd Numbers

The exercise prints numbers in a range and labels each one as even or odd. The `%` operator gives the remainder after division, so a number is even when `number % 2 === 0`.

```javascript
function showNumbers(limit) {
  for (let i = 0; i <= limit; i++) {
    const message = i % 2 === 0 ? 'EVEN' : 'ODD';
    console.log(i, message);
  }
}
```

The loop controls the sequence of numbers. The conditional expression classifies the current number. Keeping those roles separate makes the logic easy to read.
