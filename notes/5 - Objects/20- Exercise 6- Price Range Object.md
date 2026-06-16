# Exercise: Price Range Objects

Price range objects model categories such as inexpensive, moderate, and pricey. Each object stores a label, a tooltip, and minimum/maximum values.

```javascript
const priceRanges = [
  { label: '$', tooltip: 'Inexpensive', minPerPerson: 0, maxPerPerson: 10 },
  { label: '$$', tooltip: 'Moderate', minPerPerson: 11, maxPerPerson: 20 },
  { label: '$$$', tooltip: 'Expensive', minPerPerson: 21, maxPerPerson: 50 }
];
```

The range objects make UI labels and filtering rules part of the same representation. A restaurant can then store an average price, and the program can compare that value against these ranges.
