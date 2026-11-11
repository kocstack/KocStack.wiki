# SQL commands, parameters and providers

[Čeština](CS-Databaze-SQL-a-providery) · [English](EN-SQL-commands-parameters-and-providers) · [Home](Home)

DefaultDb selects the connection and DbCommandWrapper manages a command's lifetime. Create one per operation and dispose it.

```csharp
using var db = KocStack.Data.DefaultDb.GetCommandWrapper();
db.CommandText = @"select ProductID, Name, Price
                   from dbo.Product where Price >= @minPrice";
db.AddParameter("minPrice", 100m);
System.Data.DataTable rows = db.ExecuteDataTable();
```

Typed projection example:

```csharp
public sealed class ProductRow
{
    public long ProductID { get; set; }
    public string Name { get; set; } = "";
}
// Inside a method:
// db.CommandText = "select ProductID, Name from dbo.Product";
// var products = db.ExcecuteToListItems<ProductRow>();
```

The actual historical spelling is **ExcecuteToListItems**, and similarly ExcecuteToFirstItem. Mapping matches column names to object properties. ExecuteScalarInt/Long/String read one value, ExecuteNonQuery returns affected rows, and ExecuteDataSet returns multiple tables. DataTableExtensions provide typed row reads in KocStack.Data.

AddParameter, AddDbParameter and AddArrayParameters handle values. Table names, column names and sort expressions require an allowlist; they are not value parameters. SQL dialects still differ in paging, types and functions.

GetCommandWrapper("archive") selects a named connection. CustomDB<T> or an IDefaultDB implementation can supply a custom wrapper. The KocStack provider registry is distinct from System.Data.Common.DbProviderFactories.

```csharp
// Requires an Npgsql package compatible with the application:
KocStack.Data.DbProviderFactories.SetFactory(
    "PGSQL", Npgsql.NpgsqlFactory.Instance,
    KocStack.Data.DbCommandWrapper.ProviderSyntaxType.PostgreSQL);
```

Register the provider before first use. Recognition of a provider does not prove every generated query has been validated on it. Test grid paging and count on the actual database.

ExecuteReader keeps resources open while reading; materialized tables/lists are often simpler. Never blindly retry a failed write: the server may have committed before the response was lost. Use idempotence or an explicit status check.
