# Exercise: Constructor Function for a Post

A constructor is useful when many objects need the same shape. The post constructor initializes the values that are known when a draft is created and supplies defaults for the rest.

```javascript
function Post(title, body, author) {
  this.title = title;
  this.body = body;
  this.author = author;
  this.views = 0;
  this.comments = [];
  this.isLive = false;
}
```

The defaults express the state of a new unpublished post: no views, no comments, and not live yet.
