**Typin** uses middleware pipeline to execute commands. The pipeline starts just after parsing command input. By default it consists only of Typin middlewares that are always executed at the end of the pipeline, just before `IMiddlewareExtensions.PipelineTermination` action. 
\
\
![typin-middleware-pipeline](https://raw.githubusercontent.com/adambajguz/Typin/master/.img/typin-middleware-pipeline.png)

**Default/Internal Typin middleware pipeline structure:**
`ResolveCommandSchema` -> `HandleVersionOption` -> `ResolveCommandInstance` -> `HandleInteractiveDirective` -> `HandleHelpOption` -> `HandleInteractiveCommands` -> `ExecuteCommand`.

> You can use a command to list all middlewares in the app in their execution order: [source](https://github.com/adambajguz/Typin/blob/master/src/TypinExamples/TypinExamples.Infrastructure.TypinWeb/Commands/PipelineCommand.cs).


**Default/Internal Typin middleware pipeline execution visualization:**
```ini
==============================================================================================================================================
 Middleware type name                                         | Assembly
==============================================================================================================================================
 Typin.Internal.Pipeline.ResolveCommandSchemaAndInstance      | Typin, Version=3.0.2.0, Culture=neutral, PublicKeyToken=null
 Typin.Internal.Pipeline.InitializeDirectives                 | Typin, Version=3.0.2.0, Culture=neutral, PublicKeyToken=null
 Typin.Internal.Pipeline.ExecuteDirectivesSubpipeline         | Typin, Version=3.0.2.0, Culture=neutral, PublicKeyToken=null
 Typin.Internal.Pipeline.HandleSpecialOptions                 | Typin, Version=3.0.2.0, Culture=neutral, PublicKeyToken=null
 Typin.Internal.Pipeline.BindInput                            | Typin, Version=3.0.2.0, Culture=neutral, PublicKeyToken=null
 InteractiveModeExample.Middlewares.ExecutionTimingMiddleware | InteractiveModeExample, Version=3.0.2.0, Culture=neutral, PublicKeyToken=null
 Typin.Internal.Pipeline.ExecuteCommand                       | Typin, Version=3.0.2.0, Culture=neutral, PublicKeyToken=null
 <PipelineTermination>                                        |
 Typin.Internal.Pipeline.ExecuteCommand                       | Typin, Version=3.0.2.0, Culture=neutral, PublicKeyToken=null
 InteractiveModeExample.Middlewares.ExecutionTimingMiddleware | InteractiveModeExample, Version=3.0.2.0, Culture=neutral, PublicKeyToken=null
 Typin.Internal.Pipeline.BindInput                            | Typin, Version=3.0.2.0, Culture=neutral, PublicKeyToken=null
 Typin.Internal.Pipeline.HandleSpecialOptions                 | Typin, Version=3.0.2.0, Culture=neutral, PublicKeyToken=null
 Typin.Internal.Pipeline.ExecuteDirectivesSubpipeline         | Typin, Version=3.0.2.0, Culture=neutral, PublicKeyToken=null
 Typin.Internal.Pipeline.InitializeDirectives                 | Typin, Version=3.0.2.0, Culture=neutral, PublicKeyToken=null
 Typin.Internal.Pipeline.ResolveCommandSchemaAndInstance      | Typin, Version=3.0.2.0, Culture=neutral, PublicKeyToken=null
==============================================================================================================================================
```

## Writing custom middlewares

To define a middleware, just create a new class that implements the IMiddleware interface:

``` c#
public sealed class ExampleMiddleware : IMiddleware
{
    public async Task HandleAsync(ICliContext context, CommandPipelineHandlerDelegate next, CancellationToken cancellationToken)
    {
        context.Console.Output.WriteLine("-- Before command execution --");

        await next();

        context.Console.Output.WriteLine("-- After command execution-- ");
    }
}
```

To implement `IMiddleware`, the class needs to define an `HandleAsync` method. This is the method that gets by called Typin when the pipeline is executed.

It is also possible to using dependency injection in IMiddleware implementation class, e.g.,

``` c#
public sealed class ExampleMiddleware : IMiddleware
{
    private readonly IConsole _console;

    public ExampleMiddleware (IConsole console)
    {
        _console = console;
    }

    public async Task HandleAsync(ICliContext context, CommandPipelineHandlerDelegate next, CancellationToken cancellationToken)
    {
        context.Console.Output.WriteLine("-- Before command execution --");

        await next();

        _console.Output.WriteLine("-- After command execution-- ");
    }
}
```