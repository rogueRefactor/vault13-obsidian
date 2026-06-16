# Dates

The `Date` object represents dates and times.

```javascript
const now = new Date();
const date1 = new Date('May 11 2018 09:00');
const date2 = new Date(2018, 4, 11, 9);
```

JavaScript month numbers in the numeric constructor are zero-based, so `4` represents May.

Date objects provide methods for reading and changing components:

```javascript
now.getFullYear();
now.setFullYear(2017);
```

They can also be converted to strings for display or serialization. Use date methods carefully because formatting and time zones can affect the visible result.
