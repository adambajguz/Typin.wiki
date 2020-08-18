### Exception handling

By default all exceptions are handled using `DefaultExceptionHandler` class instance. Howeever, it is possible to customize the behavior with a custom implementation of `ICliExceptionHandler`.

``` c#
    public class CustomExceptionHandler : ICliExceptionHandler
    {
        public void HandleTypinException(ICliContext context, TypinException ex)
        {
            WriteError(context.Console, ex.ToString());
            context.Console.Error.WriteLine();

            ex.ShowHelp = false;
        }

        public void HandleDirectiveException(ICliContext context, DirectiveException ex)
        {
            WriteError(context.Console, ex.ToString());
            context.Console.Error.WriteLine();
        }

        public void HandleCommandException(ICliContext context, CommandException ex)
        {
            WriteError(context.Console, ex.ToString());
            context.Console.Error.WriteLine();
        }

        public void HandleException(ICliContext context, Exception ex)
        {
            WriteError(context.Console, ex.ToString());
            context.Console.Error.WriteLine();
        }

        protected static void WriteError(IConsole console, string message)
        {
            console.WithForegroundColor(ConsoleColor.DarkRed, () => console.Error.WriteLine(message));
        }
    }
```

To register the custom exception handler use:

``` c#
    builder.UseExceptionHandler(new CustomExceptionHandler()))
    //or
    builder.UseExceptionHandler<CustomExceptionHandler>();
```