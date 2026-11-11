# SQL wrapper, parametry a výsledky

[Čeština](CS-Databaze-SQL-a-providery) · [English](EN-SQL-commands-parameters-and-providers) · [Home](Home)

**Core:** `DefaultDb` vybírá připojení, `DbCommandWrapper` obaluje příkaz a jeho životní cyklus. Příkaz vytvářejte pro jednu operaci a uvolněte pomocí `using`.

```csharp
using var db = KocStack.Data.DefaultDb.GetCommandWrapper();
db.CommandText = @"select ProductID, Name, Price
                   from dbo.Product where Price >= @minPrice";
db.AddParameter("minPrice", 100m);
System.Data.DataTable rows = db.ExecuteDataTable();
```

Pro typovanou projekci:

```csharp
public sealed class ProductRow
{
    public long ProductID { get; set; }
    public string Name { get; set; } = "";
}
// Uvnitř metody:
// db.CommandText = "select ProductID, Name from dbo.Product";
// var products = db.ExcecuteToListItems<ProductRow>();
```

Název metody je skutečně **`ExcecuteToListItems`**, stejně jako `ExcecuteToFirstItem`. Mapper plní vlastnosti podle názvů sloupců. `ExecuteScalarInt/Long/String` jsou pro jednu hodnotu, `ExecuteNonQuery` vrací počet zasažených řádků, `ExecuteDataSet` více tabulek. `DataTableExtensions` obsahují typovaná čtení jako `GetString` a `GetLong`; používejte jejich namespace `KocStack.Data`.

## Parametry a SQL syntaxe

`AddParameter`, `AddDbParameter` a `AddArrayParameters` připravují hodnoty. Názvy tabulek, sloupců a řazení nejsou hodnotové parametry: vybírejte je z předem definovaného seznamu. Přizpůsobte SQL konkrétnímu provideru; parametrizace nepřekládá `LIMIT`, `TOP` ani datové typy mezi DB.

`GetCommandWrapper("archive")` použije pojmenované připojení. Vlastní wrapper lze zavést přes `CustomDB<T>` nebo vlastní `IDefaultDB`. Nezaměňujte `System.Data.Common.DbProviderFactories` s registry KocStacku.

```csharp
// Vyžaduje balíček Npgsql odpovídající projektu:
KocStack.Data.DbProviderFactories.SetFactory(
    "PGSQL", Npgsql.NpgsqlFactory.Instance,
    KocStack.Data.DbCommandWrapper.ProviderSyntaxType.PostgreSQL);
```

KocStack umí rozpoznávat další providery, to ale neprokazuje ověření každého generovaného SQL a dialektu. Obecné gridové stránkování vždy prověřte na cílové DB.

## Životnost a opakování

`ExecuteReader` vyžaduje správné uvolnění readeru a může držet DB prostředky po celou dobu čtení. Pro běžné projekce preferujte materializovanou tabulku nebo seznam. Neopakujte slepě zápis po chybě připojení: server jej mohl provést, i když klient neobdržel potvrzení. Použijte idempotentní operaci nebo explicitní zjištění stavu.
