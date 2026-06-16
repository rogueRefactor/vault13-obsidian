# Separation of Concerns

Separation of concerns means each file or layer should focus on one kind of responsibility. HTML should describe content and structure, CSS should describe presentation, and JavaScript should describe behavior.

Putting all JavaScript directly inside an HTML file may work for tiny examples, but it becomes hard to read and maintain as the program grows. Moving code into a separate `.js` file makes the structure clearer and keeps behavior separate from markup.

```html
<script src="index.js"></script>
```

This separation also improves reuse. The same script can be connected to a page without mixing implementation details into the HTML. The point is not ceremony; it is to make each part of the application easier to reason about and change.
