# První konzolová aplikace

[Čeština](CS-Zaciname-Konzole) · [English](EN-First-console-application) · [Home](Home)

**Modul:** Core. Cílem je provést parametrizované čtení a zapsat zprávu. Nepotřebujete Web ani EF.

## 1. Projekt a konfigurace

Vytvořte konzoli pro framework používaný projektem a přidejte připnutý `KocStack.Core`. Například pro prostředí se stávajícím Core 1.0.4:

```powershell
dotnet new console -n KocStackConsole -f net8.0
cd KocStackConsole
dotnet add package KocStack.Core --version 1.0.4
```

Obnova používá váš projektový NuGet feed. Pro nové funkce nevolte verzi podle čísla v rozpracovaném `.nuspec`; musí být skutečně k dispozici.

`kocstack.config` umístěte do adresáře aplikace nebo jeho předka. Ve vývoji jej lze kopírovat k výstupu přes `CopyToOutputDirectory`; v nasazení patří do trvalé konfigurace instance, mimo přepisovaný release adresář.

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

Příklad používá lokální SQL Server a vývojový certifikát. Produkční TLS a přihlášení nastavte podle prostředí. U .NET 10 implementace mapuje jméno `System.Data.SqlClient` i `Microsoft.Data.SqlClient` na Microsoft.Data.SqlClient; starší varianty používají System.Data.SqlClient.

## 2. Program.cs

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

`DefaultDb.GetCommandWrapper()` používá výchozí connection string. `using` uzavře příkaz a připojení. Hodnoty předávejte jako parametry; neskládejte je do SQL interpolací.

## 3. Co ověřit

Spusťte aplikaci a ověřte vrácenou hodnotu. Potom změňte `BatchSize` a aplikaci restartujte. Pro změny konfigurace za běhu použijte [GlobalConfig](CS-Konfigurace-Databazova-konfigurace). Záměrně chybný název DB má vyvolat chybu připojení, nikoli falešnou zprávu o úspěchu.

Pro PostgreSQL přidejte kompatibilní Npgsql, před prvním použitím zaregistrujte `KocStack.Data.DbProviderFactories.SetFactory("PGSQL", Npgsql.NpgsqlFactory.Instance)` a v configu nastavte `providerName="PGSQL"` s PostgreSQL connection stringem. Podrobnosti: [SQL a providery](CS-Databaze-SQL-a-providery).
