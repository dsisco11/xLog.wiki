The settings for xLog can be modified at any time by accessing the *Settings* within *xLogEngine*
```csharp
xLogEngine.Settings.showSources = false;
xLogEngine.Settings.Timestamp_Format = "dd:HH:mm:ss tt";
```

The settings contain options for everything from stripping color codes from logs, to what directory logs should be output to, to a custom log line formatter, to how many spaces are between a log lines text and its timestamp.