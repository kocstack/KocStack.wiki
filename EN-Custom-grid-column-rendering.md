# Custom grid column rendering

[Čeština](CS-Gridy-Vlastni-sloupec) · [English](EN-Custom-grid-column-rendering) · [Home](Home)

A GridColumn subclass can change MVC HTML without changing SQL. The old numeric-time example replaced a decimal point with a colon, which does not define a sound time conversion. Use an appropriate time type rather than treating a fraction of an hour as minutes.

## Renderer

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

The value is HTML-encoded and the CSS class is fixed. GetColumnValue preserves DataFieldName mapping. The API and exports can use the original value through a different output path.

[Download the source and checks](https://raw.githubusercontent.com/wiki/kocstack/KocStack/examples/KocStack-UI-examples.zip).

## Replace the existing column in place

Inside your controller's GetGridDefinition:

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

InitGridColumnFrom copies a specific set of properties, not every possible current/future property. Width and Hidden are copied explicitly here. Check additional application metadata too. Replacing at the original index preserves order.

Test ordinary text, DBNull, HTML-sensitive characters and the actual DataFieldName. The example was compiled against shared sources and tests cover encoding and null output. SQL sorting/filtering still uses the original data column. Never send badge HTML blindly into CSV/XLS. Hiding a value in MVC is not protection of its API or export representation.
