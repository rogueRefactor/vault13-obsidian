# Exercise: Grade

The grade exercise first computes an average, then maps that average to a letter grade. Separating those two ideas makes the function easier to reason about.

```javascript
function calculateGrade(marks) {
  const average = calculateAverage(marks);

  if (average < 60) return 'F';
  if (average < 70) return 'D';
  if (average < 80) return 'C';
  if (average < 90) return 'B';
  return 'A';
}

function calculateAverage(array) {
  let sum = 0;
  for (let value of array) sum += value;
  return sum / array.length;
}
```

The conditions are ordered from lowest range to highest. Once a condition matches, the function returns immediately, so no later checks are needed.
