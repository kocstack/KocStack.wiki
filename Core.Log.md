# Using:
```c#
Logger.Error
Logger.Warn
Logger.Debug
```

FirstXXX (FirstWarn) - Only 1 message for TimeSpan

WriteMessage / WriteFirstMessage  - more specific logging

Logger.SetLogWriter

### Multiple loggers:
```c#
DBAsyncLogger al = new DBAsyncLogger
{
    ConnectionStringName = "connection string to database"
};
Logger.SetLogWriter(al);
AppMultiLog = new MultiLogWriterSync();
AppMultiLog.RequireAllLogs = false;
AppMultiLog.SetWriter("db", al);

Logger.SetLogWriter(AppMultiLog);
```
### LogWriters
RollingFileLogger

ConsoleLogger

DBAsyncLogger  - use this sql - or change it with .CommandText
```SQL
 insert into dbo.ApplicationLog (Created, Level, Message, MessageDetail, Source, ApplicationName, ServerName, ClientInfo, RequestInfo)
values( CURRENT_TIMESTAMP, @Level, @Message, @MessageDetail, @Source, @ApplicationName, @ServerName, @ClientInfo, @RequestInfo)
)
```
MemoryQueueLogger

DefaultFileLogger

or use interface ILogWriter for custom logger





