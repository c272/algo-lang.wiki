You may have noticed in other documentation pages that `import` phrases are used quite frequently. They allow you to run other Algo scripts on your filesystem, relative to the directory that you're executing in, and also allow you to import the standard library.

Let's say that I have created two files, `a.ag` and `b.ag`, in the same folder. If I do the following inside `a.ag`:
```
import "b";
```

The entirety of script `b` will run when that line is called. You can use script `b` to define libraries to use, objects, or execute some commands, and they're all executed in the **same scope as `a.ag`**.

## Standard Library
`import` statements are also useful for using the standard library. Any files in 