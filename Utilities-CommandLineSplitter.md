In **Typin **arguments in both interactive and normal modes are split with `CommandLineSplitter` utility class. This ensures a consistent argument delimiting and escaping across all platforms. This class is also accessible to programmers as a public utility. It is based on a solution provided by [Mikescher](https://stackoverflow.com/questions/298830/split-string-containing-command-line-parameters-into-string-in-c-sharp).

Example usage: 

```c#
IEnumerable<string> split = CommandLineSplitter.Split(@"/src:""C:\tmp\Some Folder\Sub Folder"" /users:""abcdefg@hijkl.com"" tasks:""SomeTask,Some Other Task"" -someParam foo");

// split is an equivalent to: new[] { @"/src:C:\tmp\Some Folder\Sub Folder", @"/users:abcdefg@hijkl.com", @"tasks:SomeTask,Some Other Task", @"-someParam", @"foo" }
```
