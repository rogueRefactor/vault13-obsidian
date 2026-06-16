# Logical Operators

Logical operators combine or invert boolean conditions.

```javascript
let highIncome = true;
let goodCreditScore = true;

let eligibleForLoan = highIncome && goodCreditScore;
```

`&&` returns true only when both conditions are true. `||` returns true when at least one condition is true. `!` reverses a boolean value.

```javascript
let applicationRefused = !eligibleForLoan;
```

These operators let a program express real decision rules. For example, loan eligibility may require several facts to be true together, while another rule may accept any one of several possible conditions.
