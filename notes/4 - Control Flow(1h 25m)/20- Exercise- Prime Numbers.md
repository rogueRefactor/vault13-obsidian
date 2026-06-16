# Exercise: Prime Numbers

A prime number is greater than `1` and has no divisors other than `1` and itself. The exercise prints primes up to a limit by testing each candidate.

```javascript
function showPrimes(limit) {
  for (let number = 2; number <= limit; number++) {
    if (isPrime(number)) console.log(number);
  }
}

function isPrime(number) {
  for (let factor = 2; factor < number; factor++) {
    if (number % factor === 0) return false;
  }
  return true;
}
```

The helper function expresses the concept of primality directly. This keeps the outer loop focused on generating numbers and the inner logic focused on testing one number.
