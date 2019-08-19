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
public class AwesomeAlgoPlugin : IFunctionPlugin
{
    public string Name { get; set; } = "awesomeAlgoPlugin";
    public List<AlgoPluginFunction> Functions { get; set; } = new List<AlgoPluginFunction>()
    {

    }
}
```

Now you can get round to implementing your custom functionality! To create a runnable function in Algo, your functions must all adhere to the `AlgoFunctionDelegate` delegate, which is outlined below in case you can't see in VS.

```
public static AlgoValue SomeCustomFunctionality(ParserRuleContext context, params AlgoValue[] args)
{
    ...
}
```

**Here are some key tips for writing clean Algo functions:**
* If you want to return nothing from a function, use `return null`. `AlgoValue.Null` is an actual null Algo value, whereas `null` is returning nothing.
* You can check the types of your arguments by using `args[i].Type == AlgoValueType.x`.
* Use `Error.Fatal` to throw errors instead of `Error.FatalNoContext`, it helps the user trace the error. You can pass in the `ParserRuleContext` provided in the arguments of the function.