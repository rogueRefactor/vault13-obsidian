# Switch Case

`switch...case` selects a branch by comparing one expression against several possible values.

```javascript
let role = 'guest';

switch (role) {
  case 'guest':
    console.log('Guest User');
    break;
  case 'moderator':
    console.log('Moderator User');
    break;
  default:
    console.log('Unknown User');
}
```

Each `case` represents a specific value. `break` stops execution from falling into the next case. `default` handles values that do not match any listed case.

A `switch` is most natural when the decision is based on one value being equal to one of several constants. For broader conditions, `if...else` is usually more flexible.
