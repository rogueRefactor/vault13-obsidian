# Exercise: Movies

The movies exercise combines filtering, sorting, and mapping into a single data-processing pipeline. The goal is to select movies from a given year with high ratings, sort them by rating, and return their titles.

```javascript
const titles = movies
  .filter(movie => movie.year === 2018 && movie.rating >= 4)
  .sort((a, b) => a.rating - b.rating)
  .reverse()
  .map(movie => movie.title);
```

Each method performs one step: `filter` selects candidates, `sort` orders them, `reverse` puts the highest ratings first, and `map` extracts the final value needed by the caller.
