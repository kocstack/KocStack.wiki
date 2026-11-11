# Definice sloupců, filtrů a řazení

[Čeština](CS-Gridy-Sloupce-a-filtry) · [English](EN-Columns-filters-and-sorting) · [Home](Home)

## Úprava automatické definice

Příklad patří do `ProductController` z rychlého startu:

```csharp
public override KocStack.Web.Grid.GridDefinitionBase GetGridDefinition()
{
    var grid = base.GetGridDefinition();
    var name = grid.GetColumn("Name");
    name.Caption = "Název";
    name.Width = 300;
    var price = grid.GetColumn("Price");
    price.Caption = "Cena";
    price.SimpleFormatString = "{0:0.00}";
    price.Option |= KocStack.Web.Grid.GridColumn.Options.FilterRange;
    price.AssertRangeColums();
    return grid;
}
```

Zachovávejte existující flagy pomocí `|=`. Prosté přiřazení `Option = ...` je odstraní. Rozsahový filtr potřebuje připravené rozsahové sloupce; historický název metody je `AssertRangeColums`.

`GridColumn.Options` obsahují mimo jiné `OnlyFilter`, `NoDataColumn`, `FilterRange`, `FilterFlags`, `NoFilterColumn`, `GroupByColumn`, `DisableEmptyValue` a `ForceExport`. Viditelnost, možnost filtrovat a možnost exportovat jsou různé věci. `Hidden` není ochrana citlivých hodnot.

## Filtr bez datového sloupce

```csharp
// using KocStack.Web.Grid;
// Uvnitř GetGridDefinition:
// var custom = grid.AddFilterColumn("expensive", "Jen drahé", "");
// V GetWherePart:
// if (col.Name == "expensive") return txt == "1" ? "Price >= 1000" : "";
```

Uvedený filtr vybírá ze dvou pevných SQL fragmentů. Text z requestu přímo nepřipojuje do SQL. Pro vlastní číselné, datumové a textové podmínky používejte existující typed cestu nebo bezpečné parametry.

`AddFilterColumn_Replace(name, co_nahrazovat, caption, defaultFilterValue)` vytváří `ReplaceFilterColumn`; `ReplaceType` určuje převod náhrady. Tuto mocnou cestu používejte jen s pevným SQL a odpovídajícím typem, ne jako vstup libovolného SQL od klienta.

## Výchozí a povinné omezení

`DefaultFilterValue` nastaví počáteční výběr. Není to serverová autorizace ani trvalé omezení dat. Povinné pravidlo patří do serverové datové cesty. `SetColumnsNoFilter()` odstraní filtry z definice, ale nemění potřebu validace requestu a pravidel přístupu.

Seznam i count musí mít stejné WHERE. Řazení požadované `sidx/sord` musí odpovídat dostupnému SQL sloupci, zvláště u aliasů. U velkých tabulek ověřte indexy, skutečný SQL dotaz a cenu COUNT.
