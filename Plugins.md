If you find a piece of functionality is lacking from Algo, you can create a **C# plugin** to add that functionality to the language! This article will give a quick tutorial as to how.

First, you will need to create a new .NET Framework 4.x Class Library, from template if possible.

![Templates](https://i.imgur.com/O7UJfke.png)

After that, download the Algo SDK, and load it in Visual Studio. You can download it from the [Releases tab,](https://github.com/c272/algo-lang/releases) or grab it from your root Algo directory, then simply add a reference to it in Visual Studio.

![Reference image.](https://i.imgur.com/XgWaSqp.png)

Now, create a new class, such as the one outlined below, for your plugin.
```
using System;
using AlgoSDK;

namespace YourNamespaceHere
{
    public class AwesomeAlgoPlugin : IFunctionPlugin
    {

    }
}
```

Next, implement the required methods and properties outlined in `IFunctionPlugin` (Visual Studio should have an option for this with the `CTRL + .` shortcut, but if not, there is an example below).

```

```


