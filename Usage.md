The first thing you need to do is initialize the xLogEngine in your programs main loop.

You can specify a specific log file if you would like output to be written to or, by default, xLog will output to a file named with the current date(datetime format can be changed in the settings).
All log files will be given the extension *.log*(can be changed in the settings).

When starting the logger it needs to know what file to output to and whether to overwrite or append it.

You can initialize the logger using all of its default settings like so:
```csharp
xLogEngine.Settings.OutputLevel = (DEBUGGING ? ELogLevel.Debug : ELogLevel.Info);
xLogEngine.Settings.LoggingLevel = (DEBUGGING ? ELogLevel.Debug : ELogLevel.Info);
xLogEngine.Begin();
```
This will cause the logger to *append* output to a file named by the current date.

keep in mind when specifying your logfile name xLog will automatically append its logfile extension to the end of it.
To specify your own file you can tell xLog to *overwrite* the file using:
```csharp
xLogEngine.Begin("myfilename");
```

or *append* to the file using:
```csharp
xLogEngine.Resume("myfilename");
```

It is also possible to start the logger without using a file, to output to the console only:
```csharp
xLogEngine.Start();
```


Now that xLog is running you can start outputting log lines!
Outputting log lines is done using a logger object (interface **ILogger**).
To get logger object use **LogFactory.GetLogger()** like so:
```csharp
LogFactory.GetLogger("main");
```
Notice that the GetLogger function accepts 2 parameters, The first parameter specifies the *Source* of output.
Log messages include sources by default so it is more clear exactly where those messages are coming from, eg what class or system.
The second parameter is the *Parent* of this logger.
When a parent is specified the source of line coming from this logger instance will show the hierarchy of parent loggers by listing the source of every parent.

The format of xLog output is like so: `[Time][Source][LogLevel]  Log message`
This format is completely configurable and any of these elements can be omitted in the settings.