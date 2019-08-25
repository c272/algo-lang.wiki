This library spans common input and output functions including file reading and writing, inputs from various devices (mouse, keyboard) and serial output.

***

### `input.get()`
Gets input from the default input method, usually the keyboard (unless one isn't connected).

**Parameters:**

None.

**Usage:**
```
let x = input.get(); //type "foo"
print x; //"foo" is printed
```

***

### `input.fromFile(path)`
Returns the contents of the given file, using relative or absolute path, based on the .NET Pathing Engine.

**Parameters:**

| Name | Description |
| ---- | ----------- |
| path | The path of the file to read from. |

**Usage:**
```
let x = input.fromFile("example.txt");
print x; //prints the contents of example.txt
```

***

### `output.toFile(path, content)`
Outputs the given string to a file, using relative or absolute path, based on the .NET Pathing Engine. Overwrites any content that was previously in the file.

**Parameters:**

| Name | Description |
| ---- | ----------- |
| path | The path of the file to write to. |
| content | The content to write to the file. Must be a string. |

**Usage:**
```
let x = "Write me somewhere!";
output.toFile("example.txt", x); //puts "Write me somewhere!" into example.txt.
```

***

### `output.setConsoleColour(colour)`
Sets the output colour for future `print` statements. The colour is an enum value from the `consoleColours` enum.

**Parameters:**

| Name | Description |
| ---- | ----------- |
| colour | A `consoleColours` enum value. |

**Usage:**
```
output.setConsoleColour(consoleColour.Black); //set the console text colour to black
```