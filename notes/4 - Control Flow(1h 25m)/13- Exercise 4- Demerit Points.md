# Exercise: Demerit Points

The speed-checking exercise converts a numeric speed into either an approval, a point count, or a suspension message. Speeds up to the limit are acceptable. Above the limit, every 5 km/h over the limit adds one demerit point.

```javascript
function checkSpeed(speed) {
  const speedLimit = 70;
  const kmPerPoint = 5;

  if (speed <= speedLimit) return 'Ok';

  const points = Math.floor((speed - speedLimit) / kmPerPoint);
  if (points >= 12) return 'License suspended';
  return points;
}
```

`Math.floor` matters because partial groups of 5 should not count as a full point. The program first handles the simple allowed case, then calculates points only when needed.
