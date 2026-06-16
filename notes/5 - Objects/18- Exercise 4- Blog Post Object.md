# Exercise: Blog Post Object

A blog post object groups the data needed to describe a post.

```javascript
const post = {
  title: 'a',
  body: 'b',
  author: 'c',
  views: 10,
  comments: [
    { author: 'a', body: 'b' },
    { author: 'c', body: 'd' }
  ],
  isLive: true
};
```

The interesting part is nesting. Comments are themselves objects, and the post stores an array of them. Objects and arrays combine naturally to model structured data.
