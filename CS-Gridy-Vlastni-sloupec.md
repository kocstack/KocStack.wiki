# Vlastní vykreslení gridového sloupce

[Čeština](CS-Gridy-Vlastni-sloupec) · [English](EN-Custom-grid-column-rendering) · [Home](Home)

Potomek `GridColumn` může změnit HTML zobrazení hodnoty bez změny SQL projekce. Původní GitHub příklad převáděl desetinné číslo na čas nahrazením tečky dvojtečkou; to samo neurčuje význam času. Pro skutečný čas použijte vhodný typ a časové prvky, nikoli zaměňování zlomku hodiny za minuty.

## HTML renderer

```csharp
using System.Data;
using System.Globalization;
using System.Text.Encodings.Web;
using KocStack.Web.Grid;

public sealed class BadgeColumn : GridColumn
{
    public override string MvcCellString(DataRow row)
    {
        object raw = GetColumnValue(row);
        if (raw == null || raw == DBNull.Value) return "";
        string text = HtmlEncoder.Default.Encode(
            Convert.ToString(raw, CultureInfo.InvariantCulture) ?? "");
        return $"<span class=\"badge bg-secondary\">{text}</span>";
    }
}
```

Hodnota je escapovaná a CSS třída pevná. `GetColumnValue` zachovává mapování `DataFieldName`. Renderer řeší MPA HTML buňku; API, SQL řazení a export mohou pracovat s původní hodnotou a jinou cestou.

## Nahrazení sloupce bez změny pořadí

Uvnitř `GetGridDefinition()` svého controlleru:

```csharp
var grid = base.GetGridDefinition();
var original = grid.GetColumn("Name");
var replacement = new BadgeColumn();
replacement.InitGridColumnFrom(original);
replacement.Width = original.Width;
replacement.Hidden = original.Hidden;
int index = grid.Columns.IndexOf(original);
grid.Columns[index] = replacement;
return grid;
```

`InitGridColumnFrom` kopíruje konkrétní sadu vlastností, ne všechny budoucí properties automaticky. Width a Hidden se zde přenášejí explicitně. Pokud aplikace používá vlastní metadata, zkontrolujte také jejich přenos. Neodebírejte a nepřidávejte sloupec na konec, pokud chcete zachovat pořadí.

## Ověření a export

Zkontrolujte běžnou hodnotu, DBNull, HTML znaky a správné DataFieldName. Funkční test ověřil escapování a prázdnou hodnotu; kompilace ověřila také nahrazení v seznamu grid.Columns. SQL filtrování a řazení stále používá původní datový sloupec.

Neposílejte badge HTML přímo do CSV/XLS. Ověřte konkrétní exportní renderer a datovou cestu. Skrytí citlivého údaje přes CSS nebo přepsání MvcCellString nechrání API/export; to řeší samostatná ochrana dat. Viz [výpočty a exporty](CS-Gridy-Vypocty-a-exporty).

[Zdrojové soubory a kontroly](https://raw.githubusercontent.com/wiki/kocstack/KocStack/examples/KocStack-UI-examples.zip).
