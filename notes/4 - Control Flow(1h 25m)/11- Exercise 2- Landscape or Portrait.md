# Exercise: Landscape or Portrait

A picture is landscape when its width is greater than its height. It is portrait when the height is greater.

```javascript
function isLandscape(width, height) {
  return width > height;
}
```

The function naturally returns a boolean because the question itself is yes-or-no. Avoid unnecessary `if...else` blocks when the comparison already produces the boolean result needed by the caller.
