When casting, you can only go one way, "up the heirarchy".
Here's the route that a value will take when you're casting.

```
integer -> rational -> float -> string
integer -> boolean
```

An integer can be cast to any value (eg. rational, float, string, boolean), but only to a boolean when it's 0 or 1.

Rationals can only be cast to a float or a string, and floats can only be cast to string. Strings cannot be cast to anything.