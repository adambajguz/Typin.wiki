**Typin** is a simple to use, yet powerful framework for building both interactive command line applications and command line tools. It is build based on the code of [CliFx](https://github.com/Tyrrrz/CliFx).

## Setup

Install the package via [NuGet](https://nuget.org/packages/Typin): `dotnet add package Typin`

![quick start animated](https://i.imgur.com/uouNh2u.gif)

To turn your application into a command line interface you need to change your program's `Main` method so that it delegates execution to `CliApplication`.

The following code will create and run a default `CliApplication` that will resolve commands defined in the calling assembly. Using fluent interface provided by `CliApplicationBuilder` you can easily configure different aspects of your application.

```c#
public static class Program
{
    public static async Task<int> Main() =>
        await new CliApplicationBuilder()
            .AddCommandsFromThisAssembly()
            .Build()
            .RunAsync();
}
```

It is also possible to use a startup class to configure application.

```c#
public static class Program
{
    public static async Task<int> Main() =>
        await new CliApplicationBuilder()
            .UseStartup<CliStartup>()
            .Build()
            .RunAsync();
}

public class CliStartup : ICliStartup
{
    public void ConfigureServices(IServiceCollection services)
    {
        // Register services
        services.AddSingleton<ICustomService, CustomService>();
    }

    public void Configure(CliApplicationBuilder app)
    {
        app.AddCommandsFromThisAssembly()
           .AddDirective<DebugDirective>()
           .AddDirective<PreviewDirective>()
           .UseInteractiveMode();
    }
}
```

### Defining commands

In order to add functionality to your application, you need to define at least one command. Commands are essentially entry points through which the user can interact with your application. You can think of them as something similar to controllers in ASP.NET Core.

To define a command, just create a new class that implements the `ICommand` interface and annotate it with `[Command]` attribute:

```c#
[Command]
public class HelloWorldCommand : ICommand
{
    public ValueTask ExecuteAsync(IConsole console)
    {
        console.Output.WriteLine("Hello world!");

        // Return empty task because our command executes synchronously
        return default;
    }
}
```

To implement `ICommand`, the class needs to define the `ExecuteAsync` method. This is the method that gets called when the user executes the command.

To facilitate both asynchronous and synchronous execution, this method returns a `ValueTask`. Since the simple command above executes synchronously, we can just put `return default` at the end. In an asynchronous command, however, we would use the `async`/`await` keywords instead.

As a parameter, this method takes an instance of `IConsole`, an abstraction around the system console. You should use this abstraction in places where you would normally use `System.Console`, in order to make your command testable.

With this basic setup, the user can execute your application and get a greeting in return:

```sh
> myapp.exe

Hello world!
```

### Help and version options

Out of the box, your application now also supports the built-in help and version options:

```sh
> myapp.exe --help

MyApp v1.0

Usage
  myapp.exe

Options
  -h|--help         Shows help text.
  --version         Shows version information.
```

```sh
> myapp.exe --version

v1.0
```