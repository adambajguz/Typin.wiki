**Typin** provides an easy way to write functional tests for your commands thanks to the `IConsole` interface.

You can use `VirtualConsole` to replace the application's stdin, stdout and stderr with your own streams. It has multiple constructor overloads allowing you to specify the exact set of streams that you want. Streams which are not provided by you are replaced with stubs, i.e. `VirtualConsole` doesn't leak to `System.Console` in any way.

Let's assume you want to test a simple command such as this one.

```c#
[Command]
public class ConcatCommand : ICommand
{
    [CommandOption("left")]
    public string Left { get; set; } = "Hello";

    [CommandOption("right")]
    public string Right { get; set; } = "world";

    public ValueTask ExecuteAsync(IConsole console)
    {
        console.Output.Write(Left);
        console.Output.Write(' ');
        console.Output.Write(Right);

        return default;
    }
}
```

By substituting `IConsole` you can write your test cases like this:

```c#
[Test]
public async Task ConcatCommand_Test()
{
    // Arrange
    await using var stdOut = new MemoryStream();
    var console = new VirtualConsole(output: stdOut);

    var command = new ConcatCommand
    {
        Left = "foo",
        Right = "bar"
    };

    // Act
    await command.ExecuteAsync(console);
    var stdOutData = console.Output.Encoding.GetString(stdOut.ToArray());

    // Assert
    Assert.That(stdOutData, Is.EqualTo("foo bar"));
}
```

And if you want, you can also test the whole application in a similar fashion:

```c#
[Test]
public async Task ConcatCommand_Test()
{
    // Arrange
    await using var stdOut = new MemoryStream();
    var console = new VirtualConsole(output: stdOut);

    var app = new CliApplicationBuilder()
        .AddCommand(typeof(ConcatCommand))
        .UseConsole(console)
        .Build();

    var args = new[] {"--left", "foo", "--right", "bar"};
    var envVars = new Dictionary<string, string>();

    // Act
    await app.RunAsync(args, envVars);
    var stdOutData = console.Output.Encoding.GetString(stdOut.ToArray());

    // Assert
    Assert.That(stdOutData, Is.EqualTo("foo bar"));
}
```

Note that Typin applications have access to underlying binary streams that allows them to write binary data directly. By using the approach outlined above, we're making the assumption that the application is only expected to produce text output.