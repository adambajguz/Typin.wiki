Since Typin 3.0 an ability to define custom CLI modes was added. The changes included new services and interfaces:
- `ICliCommandExecutor` - CLI command executor. Calling `ICliCommandExecutor.ExecuteCommandAsync` creates a new DI scope and executes a command-line. A scope is defined as a lifetime of a command execution pipeline that includes directives handling.
- `ICliMode` - CLI mode definition abstraction with a single method - `ExecuteAsync` that passes command-line arguments from `RunAsync` and a command executor instance.
- `ICliApplicationLifetime` - provides methods to switch and get current CLI mode.

> A mode in which the application has started can be obtainedwith `ApplicationConfiguration.StartupMode`.
