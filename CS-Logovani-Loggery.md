# Zapojení loggerů

[Čeština](CS-Logovani-Loggery) · [English](EN-Configuring-loggers) · [Home](Home)

**Core**, namespace `KocStack.Log`. Základní logger nastavte při startu před první operací:

```csharp
using KocStack.Log;
var outputs = new MultiLogWriterSync { RequireAllLogs = false };
outputs.SetWriter("console", new ConsoleLogger());
outputs.SetWriter("database", new DBAsyncLogger { ConnectionStringName = "db" });
Logger.SetLogWriter(outputs);
Logger.Info("Start importu objednávek");
```

`DBAsyncLogger` frontuje zápisy do DB. Výchozí SQL vkládá do `dbo.ApplicationLog` sloupce Created, Level, Message, MessageDetail, Source, ApplicationName, ServerName, ClientInfo a RequestInfo. Připravte jejich kompatibilní model nebo upravte `CommandText` loggeru. Konzolová ukázka bez logovací tabulky proto používá jen ConsoleLogger.

`MultiLogWriterSync.RequireAllLogs` určuje požadavek na úspěch výstupů; není to distribuovaná transakce. Asynchronní logger při výpadku využívá vlastní chybovou/fallback cestu. Ověřte právo zápisu souborů a chování ukončení hostitele, zejména u krátké konzolové úlohy: zpráva vložená do fronty nemusí být již v DB.

## Výběr výstupu

| Třída | Použití |
|---|---|
| ConsoleLogger | Konzole, vývoj, stdout hostitele |
| DBAsyncLogger | Provozní log do ApplicationLog, asynchronní zápis |
| RollingFileLogger | Soubory s rotací podle nastavení loggeru |
| DefaultFileLogger | Jednoduchá souborová větev |
| MemoryQueueLogger | Poslední zprávy v paměti procesu |
| ILogWriter | Vlastní cíl, návratový kód zápisu |

## Zprávy, výjimky a omezení opakování

```csharp
using KocStack.Log;
try
{
    // Zde proběhne operace aplikace.
}
catch (Exception ex)
{
    Logger.Error(ex, "Import objednávek selhal");
    throw;
}
Logger.FirstWarn("Externí zdroj dočasně nedostupný", TimeSpan.FromMinutes(5));
```

Výjimka obsahuje kontext a stack, samotné `ex.Message` zpravidla nestačí. Pokud může výjimka obsahovat citlivý vstup, vytvořte bezpečný popis a korelační ID podle pravidel aplikace. `FirstWarn`/`FirstError`/`WriteFirstMessage` omezují opakování stejné zprávy; nejsou čítačem všech událostí.

`Logger.AddLogExtender` doplní `LogMessage` například o identifikaci aplikace. Extender nesmí při chybě znovu volat tentýž logger a způsobit rekurzi. Konkrétní úrovně a množství detailů držte konzistentní v rámci projektu.
