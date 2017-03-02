# Logman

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