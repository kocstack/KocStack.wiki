# Computed columns and exports

[Čeština](CS-Gridy-Vypocty-a-exporty) · [English](EN-Computed-columns-and-exports) · [Home](Home)

Values calculated after the SQL query cannot automatically participate in database WHERE or ORDER BY. Distinguish presentation-only calculation from a value needed for filtering and sorting.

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

The query must contain ProductID and Name. Also define DisplayLabel in the grid and disable SQL operations that lack a database counterpart. Alternatively calculate a provider-appropriate SQL alias.

For simple presentation changes use SimpleFormatString, DataFieldName or a GridColumn.MvcCellString override. Encode untrusted HTML content. Ensure an HTML renderer does not accidentally send markup into spreadsheets or PDF.

## Export contract

ExportColumns and ShowInExport choose export fields. **This layer does not provide universal ready-made GetXls/GetPdf endpoints.** Application controller bases and renderer libraries implement the final document output.

An export should apply the same filters, permissions and sorting as the list, load the intended complete dataset or bounded batches, choose safe export values and then invoke its renderer with a correct file type/name. GetGridModelFromJQGridRequest<SimpleModel>(true) can load all data for small outputs; it is not a memory-unlimited export engine.

Compare UI, API and export row counts and values under the same filter. Include date/time, numbers, nulls, access restrictions and sensitive fields. Custom projections and aliases must preserve sensitivity explicitly; ForceExport must not bypass standard protection. See [custom columns](EN-Custom-grid-column-rendering).
