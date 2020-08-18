Typin uses [`Microsoft.Extensions.DependencyInjection`](https://nuget.org/packages/Microsoft.Extensions.DependencyInjection) (aka the built-in dependency container in ASP.NET Core) to initialize commands and directives, and to support services injection.

By default the following services are registered:

| Type                     | Lifetime  | Description                                                                     |
|--------------------------|-----------|---------------------------------------------------------------------------------|
| ApplicationMetadata      | Singleton | Metadata associated with the application.                                       |
| ApplicationConfiguration | Singleton | Configuration of the application.                                               |
| ICliContext              | Singleton | Command line application context.                                               |
| IConsole                 | Singleton | Provides interaction with the console.                                          |
| ICommandMiddleware       | Singleton | Represents an async continuation for the next task to execute in the pipeline.  |

Additionally, every directive, middleware, and command is registered using its interface (`IDirective`, `ICommandMiddleware`, and `ICommand`, respectively) implementation class with a lifetime set ot `Singleton`. Thus, it is possible to get an enumeration/list of all directives or commands.

Services can be registerd using `ConfigureServices` or `UseStartup`.

Typin supports also `Scoped` services. A scope begins after parsing the console input, and ends with the command execution.

```c#
public static class Program
{
    public static async Task<int> Main()
    {
        return await new CliApplicationBuilder()
            .AddCommandsFromThisAssembly()
            .AddDirectivesFromThisAssembly()
            .ConfigureServices((services) =>
            {
                // Register services
                services.AddSingleton<MyService>();
                services.AddTransient<MyCommand>();
            })
            .UseConsole<SystemConsole>()
            .Build()
            .RunAsync();
    }
}
```