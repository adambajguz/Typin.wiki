> 🔨 - upcoming
> ✔️ - current and supported
> ❌ - not supported, no updates will be provided

## 🔨 4.0.x _"Host"_

Typin 4.0 will focus on optimizations, further API improvements, and usage of source code generators.

**Goals:**
 * Optimizations and usage of source code generators,
 * GenericHost/TypinHost/CliHost,
 * Command areas,
 * Cancellation token improvements (per scope, not in `IConsole`, and injected to `ExecuteAsync`).

## 🔨 Typin 3.2.x _"Going Dynamic"_

Typin 3.2 will add dynamic command and batch mode in a backward-compatible manner.

**Goals:**
 * Dynamic commands,
 * Batch mode,
 * `Typin.Interactive` NuGet package.

## 🔨 Typin 3.1.x _"Custom Converters"_

Typin 3.1 will improve existing code and add long-awaited type converters.

**Goals:**
 * Custom type converters/binders
 * Interactive mode tests, benchmarks, and testing approach for apps

***

## ✔️ Typin 3.0.x _"Clean This Mess"_ **(CURRENT STABLE RELEASE)**

Typin 2.x.x is good and stable, but it is not perfect. Typin 3.x.x will introduce a very different but more consistent and flexible API.

**Goals:**
 * Typin.Core library
 * command execution flow redesign,
 * custom CLI modes support,
 * console IO redesign with targeted streams,
 * middleware pipeline and directives redesign, including pipelined directives.

***

## ❌ Typin 2.1.x _"Don't Negate"_

**Goals:**
 * negative numbers support,
 * support for strings with spaces by surrounding with `"` in interactive mode (to escape " type "").

## ❌ Typin 2.0 _"Love for Extensibility"_

**Goals:**
 * further dependency injection improvements, 
 * better usage of middleware pipeline to process commands,
 * option fallback with providers,
 * autocompletion and history in interactive mode,
 * service to access execution scope.

## ❌ Typin 1.0.x _"The New Beginning"_

First **Typin** release.

**Goals:**
 * interactive mode,
 * custom middlewares,
 * command manuals,
 * user-defined directives,
 * built-in DI support.
