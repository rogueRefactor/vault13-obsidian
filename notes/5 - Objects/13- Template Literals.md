# Template Literals

Template literals use backticks and make strings easier to write when they span multiple lines or include expressions.

```javascript
const name = 'John';
const message = `Hi ${name},

Thank you for joining my mailing list.`;
```

`${...}` inserts the result of a JavaScript expression into the string. This is cleaner than repeated string concatenation, especially when the message contains variables and formatting.

Template literals preserve line breaks and spacing inside the backticks. That makes them useful for messages that should visually match the source code structure.
