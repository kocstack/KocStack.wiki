# Vypočtené sloupce a exporty

[Čeština](CS-Gridy-Vypocty-a-exporty) · [English](EN-Computed-columns-and-exports) · [Home](Home)

## Hodnota dopočtená v C#

Když hodnota vznikne až po SQL dotazu, samotná DB ji neumí použít pro filtrování a řazení. Rozlišujte výpočet pro zobrazení od sloupce potřebného ve WHERE/ORDER BY.

```csharp
public override System.Data.DataTable GetDataTable(string sql)
{
    var table = base.GetDataTable(sql);
    table.Columns.Add("DisplayLabel", typeof(string));
    foreach (System.Data.DataRow row in table.Rows)
        row["DisplayLabel"] = $"{row["ProductID"]}: {row["Name"]}";
    return table;
}
```

Příklad předpokládá ProductID a Name v projekci. `DisplayLabel` současně definujte v gridu a zakažte mu SQL filtr/řazení, pokud nemá skutečný SQL protějšek. Alternativně vypočtěte alias přímo v SQL se správnou providerovou syntaxí.

Pro malé změny prezentace použijte `SimpleFormatString`, `DataFieldName` nebo vlastní `GridColumn` s `MvcCellString(DataRow)`. HTML z nespoléhajícího zdroje musí být escapované. Když vracíte HTML, ověřte, že stejný renderer nepřenese značky do XLS/PDF.

## Exportní kontrakt

`GridDefinitionBase.ExportColumns()` a `GridColumn.ShowInExport()` určují exportní výběr. Nastavení sloupců řeší, které hodnoty a popisky předáte rendereru; **KocStack sám zde neposkytuje univerzální hotové GetXls/GetPdf endpointy**. V aplikacích je přidává projektový základ controlleru a knihovny jako OfficeFormatLib, ClosedXML a FOLib.

Typický postup vlastní exportní metody:

1. Vyhodnotit stejný filtr, oprávnění a řazení jako list.
2. Získat všechna požadovaná data nebo řízené dávky, ne pouze aktuální stránku.
3. Použít exportní sloupce a jejich bezpečné hodnoty.
4. Předat je konkrétnímu rendereru a vrátit soubor se správným MIME a názvem.

Pro malé sestavy je v odvozeném controlleru dostupné `GetGridModelFromJQGridRequest<SimpleModel>(true)`. Velké výstupy zpracujte po dávkách podle implementace aplikace; příznak „all data“ není paměťově neomezený exportní engine.

## Co ověřit

Porovnejte UI list, API a export při stejném filtru. Zkontrolujte počet řádků, datum/čas, číselné hodnoty, prázdné hodnoty, oprávnění a citlivé sloupce. U Sensitive zůstávají vlastní SQL aliasy a exportní renderery odpovědností aplikace; Citlivý sloupec musí chybět už v SQL projekci; samotný atribut ani `ForceExport` nefiltrují ruční export.
