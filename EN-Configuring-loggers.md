# Configuring loggers

[Čeština](CS-Logovani-Loggery) · [English](EN-Configuring-loggers) · [Home](Home)

**Core, KocStack.Log.** Configure sinks at application startup:

```csharp
using KocStack.Log;
var outputs = new MultiLogWriterSync { RequireAllLogs = false };
outputs.SetWriter("console", new ConsoleLogger());
outputs.SetWriter("database", new DBAsyncLogger { ConnectionStringName = "db" });
Logger.SetLogWriter(outputs);
Logger.Info("Start importu objednávek");
```

DBAsyncLogger queues database writes. Its default command inserts Created, Level, Message, MessageDetail, Source, ApplicationName, ServerName, ClientInfo and RequestInfo into dbo.ApplicationLog. Prepare a compatible schema or customize CommandText. A console example without that table should use ConsoleLogger alone.

MultiLogWriterSync.RequireAllLogs controls the success requirement across sinks; it does not create a distributed transaction. Check the asynchronous logger's fallback behavior, writable file location and shutdown handling. Queuing a message does not establish that a short-lived process has already persisted it.

| Sink | Use |
|---|---|
| ConsoleLogger | stdout and development |
| DBAsyncLogger | queued ApplicationLog writes |
| RollingFileLogger | rotating files |
| DefaultFileLogger | simple file logging |
| MemoryQueueLogger | recent in-process messages |
| ILogWriter | custom destination |

## Exceptions and repeated messages

```csharp
using KocStack.Log;
try
{
    // Application operation goes here.
}
catch (Exception ex)
{
    Logger.Error(ex, "Import objednávek selhal");
    throw;
}
Logger.FirstWarn("Externí zdroj dočasně nedostupný", TimeSpan.FromMinutes(5));
```

An exception and stack are usually more informative than Message alone. If an exception can contain secrets or user data, log a safe description and correlation ID instead. FirstWarn/FirstError/WriteFirstMessage suppress repeated messages during an interval; they do not count every occurrence.

AddLogExtender enriches LogMessage with application context. An extender must not recursively call the same logger if it fails. Keep levels and detail volume consistent within the application.
