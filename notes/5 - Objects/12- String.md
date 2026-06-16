# Strings

JavaScript has string primitives and String objects. Most code uses string primitives, but JavaScript temporarily wraps them so string methods can be called.

```javascript
const message = 'This is my first message';

message.length;
message.includes('my');
message.startsWith('This');
message.endsWith('e');
message.indexOf('my');
message.replace('first', 'second');
message.toUpperCase();
message.trim();
```

Strings are immutable: methods return new strings rather than changing the original text. Indexing and methods help inspect and transform text safely.

Escape sequences represent characters that are awkward to type directly, such as quotes or new lines:

```javascript
const message = 'This is my 'first' message';
```
