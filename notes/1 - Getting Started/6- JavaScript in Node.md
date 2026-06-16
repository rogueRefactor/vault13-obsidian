# Running JavaScript in Node.js

Node.js lets JavaScript run outside the browser. Instead of loading a script through an HTML page, Node executes a JavaScript file directly from the terminal.

```bash
node index.js
```

This environment is useful for learning because it gives a fast feedback loop: edit the file, run it, inspect the output, and repeat. Browser-specific objects such as `window` are not available in Node, because Node is not a browser. Node provides its own runtime APIs instead.

The important distinction is that JavaScript is the language, while the browser and Node are different hosts for that language. Code using only core language features behaves the same, but code that depends on host APIs must be written for the environment where it runs.
