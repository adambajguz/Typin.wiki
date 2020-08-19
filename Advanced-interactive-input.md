In **interactive mode** by default advanced command input with command history and auto-completion is used.

## History

Command history is provided by `InputHistoryProvider` that (if needed) can be accessed with `InputHistory` property from `ICliContext`.
Access to `InputHistoryProvider` is useful when you want to, e.g., disable history, clear it manually, or get all entries.

Entries from the history are accessed using up/down arrows in interactive mode. Escape key clears the input and resets history selection.

## Auto-completion
To used command auto-completion simply press `Tab` or `Shift + Tab` as in normal terminal like bash or cmd.

## Input handling

When advanced interactive input is used (`builder.UseInteractiveMode();` / `builder.UseInteractiveMode(useAdvancedInput: true);`) the default behaviour of the terminal is lost, e.g., Ctrl + Backspace won't delete a word on the left side of the cursor. To overcome this problem, Typin comes with its own shortcut/key/input handling system.