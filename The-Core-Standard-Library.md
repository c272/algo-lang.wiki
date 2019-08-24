The contents of this library are automatically imported into Algo on runtime. You can call all of these *without using any import statements*. Don't try and import this library, as it will throw an error.

***

### `terminate(exitCode)`
Terminates the running Algo program, given an exit code. '0' is considered a successful execution of the program, '-1' is considered a failure. This follows C# exit code guidelines.

**Parameters:**

| Name | Description |
| ---- | ----------- |
| exitCode | The exit code to assign to the program upon termination. |

**Usage:**
```
//kill the program off.
terminate(0);
```

***

### `len(x)`
Returns the length of the string or list passed in.

**Parameters:**

| Name | Description |
| ---- | ----------- |
| x | The item to return the length of. |

**Usage:**
```
let x = [1, 2, 3];
print len(x); //3

let y = "string";
print len(y); //6
```

***

### The `string` library
The entire string library is automatically imported in `core`. To see documentation for string manipulation, click [here.](https://github.com/c272/algo-lang/wiki/The-String-Standard-Library)

***

### `str(x)`
Cast the given variable to a string, and returns it. If the cast fails, then an error is thrown.

**Parameters:**

| Name | Description |
| ---- | ----------- |
| x | The variable to cast to string. |

**Usage:**
```
let x = 40; //40
let y = str(x); //"40"
```

***

### `int(x)`
Cast the given variable to an integer, and returns it. If the cast fails, then an error is thrown.

**Parameters:**

| Name | Description |
| ---- | ----------- |
| x | The variable to cast to integer. |

**Usage:**
```
let x = "40"; //40
let y = int(x); //40
```

***

### `rat(x)`
Cast the given variable to a rational, and return it. If the cast fails, then an error is thrown.

**Parameters:**

| Name | Description |
| ---- | ----------- |
| x | The variable to cast to rational. |

**Usage:**
```
let x = "40 / 10";
let y = rat(x); // 40/10
```

***

### `flt(x)`
Cast the given variable to a float, and returns it. If the cast fails, then an error is thrown.

**Parameters:**

| Name | Description |
| ---- | ----------- |
| x | The variable to cast to float. |

**Usage:**
```
let x = "40.2323";
let y = flt(x); //40.2323
```

***

### `bool(x)`
Cast the given variable to a bool, and return it. If the cast fails, then an error is thrown.

**Parameters:**

| Name | Description |
| ---- | ----------- |
| x | The variable to cast to bool. |

**Usage:**
```
let x = "false";
let y = bool(x); //false
```

