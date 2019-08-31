Contains all string manipulation and regex functions for Algo.

***

### `string.toChars(x)`

Splits a string into its individual characters, returned in a list.

**Parameters:**

| Name | Description |
| ---- | ----------- |
| x | The string to split into characters. |

**Usage:**
```
let x = "hello";
print string.toChars(x); //["h", "e", "l", "l", "o"]
```

***

### `string.contains(base, sub)`

Checks whether a substring is contained within a string.

**Parameters:**

| Name | Description |
| ---- | ----------- |
| base | The base string to check for substrings in. |
| sub | The substring to check for. |

**Usage:**
```
if (string.contains("foo", "oo"))
{
    print "hello"; //this is printed
}
```

***

### `string.split(str, delim)`

Splits a given string using the provided delimiter, returning a list. The list is always at least one value long.

todo