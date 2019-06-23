Algo is strongly typed, but uses implicit casts to make sensible operations work properly (for example, `float + int` will create a `float`, and won't throw an error). When casting, you can only go up the casting hierarchy without using explicit casts.

Here's the route that a value will take when you're casting, starting from an integer.

```
integer -> rational -> float -> string
integer -> boolean
```

An integer can be cast to any value (eg. rational, float, string, boolean), but only to a boolean when it's 0 or 1. Rationals can only be cast to a float or a string, and floats can only be cast to string. Strings cannot be cast to anything.