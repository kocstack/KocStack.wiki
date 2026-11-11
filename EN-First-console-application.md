# First console application

[Čeština](CS-Zaciname-Konzole) · [English](EN-First-console-application) · [Home](Home)

**Module: Core.** This example reads a typed setting, sends a value as a SQL parameter and writes a console log. It does not require Web or EF.

## Project and configuration

For an application using Core 1.0.4 and .NET 8:

```powershell
dotnet new console -n KocStackConsole -f net8.0
cd KocStackConsole
dotnet add package KocStack.Core --version 1.0.4
```

Use your configured package feed and an actually available package version. A version in a development nuspec does not establish that a release exists.

Place `kocstack.config` in the application directory or a parent directory. Development projects can copy it to the output directory. Deployed instances should keep persistent configuration outside the replaceable release directory.

```xml
<configuration>
  <appSettings>
    <add key="BatchSize" value="100" />
  </appSettings>
  <connectionStrings>
    <add name="db" providerName="System.Data.SqlClient"
         connectionString="Server=localhost;Database=KocStackDemo;Integrated Security=True;TrustServerCertificate=True" />
  </connectionStrings>
</configuration>
```

The connection is a local SQL Server development example. Configure production credentials and TLS separately. In the .NET 10 source implementation both SQL Client provider names map to Microsoft.Data.SqlClient; older targets use System.Data.SqlClient.

## Program.cs

```csharp
using KocStack.Configuration;
using KocStack.Data;
using KocStack.Log;

ConfigurationManager.SetConfigurationFileName("kocstack.config");
Logger.SetLogWriter(new ConsoleLogger());
int batchSize = ConfigurationManager.AppSettingsInt("BatchSize", 100);

using var db = DefaultDb.GetCommandWrapper();
db.CommandText = "select @value";
db.AddParameter("value", batchSize);
int value = db.ExecuteScalarInt();
Logger.Info($"Ověření DB dokončeno, hodnota={value}");
```

`DefaultDb.GetCommandWrapper()` obtains the default connection. Dispose the wrapper with `using`. Pass data through parameters rather than interpolating it into SQL.

Run the program and verify the returned setting. Change BatchSize and restart. For settings refreshed while the process runs, use [GlobalConfig](EN-Typed-database-configuration). An invalid database name must produce a failure, not a success log.

For PostgreSQL install a compatible Npgsql package, register `KocStack.Data.DbProviderFactories.SetFactory("PGSQL", Npgsql.NpgsqlFactory.Instance)` before first use, and use a PostgreSQL connection string with `providerName="PGSQL"`. See [providers](EN-SQL-commands-parameters-and-providers).
