# Columns, filters and sorting

[Čeština](CS-Gridy-Sloupce-a-filtry) · [English](EN-Columns-filters-and-sorting) · [Home](Home)

Customize the automatically generated definition in the tutorial ProductController:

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

Use |= to add flags without discarding existing options. A range filter needs its range columns initialized; the historical method spelling is AssertRangeColums.

Options include OnlyFilter, NoDataColumn, FilterRange, FilterFlags, NoFilterColumn, GroupByColumn, DisableEmptyValue and ForceExport. Visibility, filtering and export selection are separate concerns. Hidden is not sensitive-data protection.

## A filter without a data column

```csharp
// using KocStack.Web.Grid;
// Inside GetGridDefinition:
// var custom = grid.AddFilterColumn("expensive", "Jen drahé", "");
// In GetWherePart:
// if (col.Name == "expensive") return txt == "1" ? "Price >= 1000" : "";
```

The example selects between fixed SQL fragments rather than interpolating arbitrary request text. Use typed existing paths or parameters for custom data. AddFilterColumn_Replace creates ReplaceFilterColumn, whose ReplaceType controls conversion. Only use it with controlled SQL and the correct type, not as an arbitrary SQL input facility.

DefaultFilterValue is an initial UI choice, not authorization or a permanent data restriction. SetColumnsNoFilter changes the definition but does not remove the need for server-side request validation. Lists and counts must use equivalent WHERE rules. Requested sorting must refer to actual SQL columns, especially with aliases. Check indexes and COUNT cost on large tables.
