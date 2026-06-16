# Exercise: Swapping Variables

Swapping two variables means exchanging their values without losing either one. If one assignment is performed directly, the original value is overwritten.

```javascript
let a = 'red';
let b = 'blue';

let c = a;
a = b;
b = c;
```

The temporary variable `c` preserves the original value of `a` while `a` is replaced by `b`. Afterward, `b` can safely receive the saved value.

The key idea is sequencing: when assignments overwrite state, preserve any value that will still be needed later.
