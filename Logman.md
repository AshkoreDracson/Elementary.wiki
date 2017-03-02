Here you'll learn most things about how to use the Logman.

## Common usage

### Logging

Logging with the Logman is simple, just call

```cs
Logman.Log(x);
```

Where `x` is any object.  
You can also specify the log level, if something is more important or if you must log an error for example

```cs
Logman.Log(x, LogLevel.Y)
```

Where `x` is any object and where `LogLevel.Y` is the log level desired.

### Log output

By default, the Logman logs only to the immediate window, if you wish to log somewhere else, or to log into multiple/all things at a time, you have to setup the Logman like so

```cs
Logman.LogOutput = LogOutput.X;
```

Where `LogOutput.X` can be any combination of said enum, it is a bit-wise enum, so for example you can set it for Console only

```cs
Logman.LogOutput = LogOutput.Console;
```

Or even, the Console, file output and immediate window at the same time

```cs
Logman.LogOutput = LogOutput.Console | LogOutput.ImmediateWindow | LogOutput.File;
```

Or if you wish to disable it

```cs
Logman.LogOutput = LogOutput.None;
```

### File output

When the log output value of the Logman contains `LogOutput.File`, it will write anything logged into a file, by default the file path is `.\\log {0}.txt` where `{0}` is an extra auto-filled part of the string where it'll register the date.

### Colors

You can change the logging colors (Console only) of the Logman depending on the log level via these properties


> Logman.DebugLogColor  
Logman.InformationLogColor  
Logman.WarningLogColor  
Logman.ErrorLogColor

These 4 properties take a `ConsoleColor` type as value

### Miscellaneous

`Logman.IncludeDate` property determines whetever or not to include the date while logging, example:

`IncludeDate = false`, output:

> Test log

`IncludeDate = true`, output:

> [MM/DD/YYYY] Test log


`Logman.IncludeTime` property determines whetever or not to include the time while logging (True by default), example:

`IncludeTime = false`, output:

> Test log

`IncludeTime = true`, output:

> [HH:MM:SS.mmm] Test log

You can combine the two to log both the date and time.