# Running JavaScript in the Browser

In a browser, JavaScript usually enters the page through a `<script>` element. The browser loads the HTML document, then executes the JavaScript so the page can respond to behavior or change content.

JavaScript written for the browser has access to browser-provided APIs. The most visible one is the console, which is useful for observing values while learning:

```javascript
console.log('Hello World');
```

The console is not the application itself; it is a diagnostic window into what the code is doing. Early examples often log values because logging makes invisible runtime behavior visible.

Script placement matters because JavaScript runs as the browser encounters it. If code tries to work with page elements before those elements exist, the program can fail. A common beginner-friendly approach is to place the script near the end of the body or use loading strategies that wait until the document is available.
