# Using:
Logger.Error
Logger.Warn
Logger.Debug

FirstXXX (FirstWarn) - Only 1 message for TimeSpan

WriteMessage / WriteFirstMessage  - more specific logging

Logger.SetLogWriter

### Multiple loggers:
`DBAsyncLogger al = new DBAsyncLogger`
`{`
    `// prozatim vsechny logy do datove db`
    `ConnectionStringName = DP3BELib.DBCONFIG.DATA_DB_NAME`
`};`
`Logger.SetLogWriter(al);`
`AppMultiLog = new MultiLogWriterSync();`
`AppMultiLog.RequireAllLogs = false;`
`AppMultiLog.SetWriter("db", al);`

`Logger.SetLogWriter(AppMultiLog);`




