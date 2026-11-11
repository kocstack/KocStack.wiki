# Conversion, reflection and collections

[Čeština](CS-Core-pomocne-funkce-Konverze-reflexe-a-kolekce) · [English](EN-Conversion-reflection-and-collections) · [Home](Home)

## Typed rows and objects

```csharp
using KocStack.Data;
using KocStack.Reflection;
var table = new System.Data.DataTable();
table.Columns.Add("ID", typeof(int));
table.Columns.Add("Name", typeof(string));
table.Rows.Add(1, "Ukázka");
int id = table.Rows[0].GetInt("ID");
List<TransferItem> items = table.ToListItems<TransferItem>();
```

TransferItem is the public example DTO from serialization. Mapping needs a suitable constructor and matching names. Respect nullability and destination types. ConversionHelper has database and nullable conversion variants; verify DBNull, empty input, malformed numbers and culture. A silent fallback is inappropriate where invalid input is a business error.

Tools provides property lookup, get/set, safe-default reads, CopyProperties and ReadRow. ReflectionTypeCache shares metadata. Prefer an explicit allowed-property list for security-sensitive input; copying every primitive property can overwrite server-managed values. Getters/setters may have side effects. For sensitive diagnostics use the dedicated safe snapshot instead of a reflective dump.

| Family | Examples | Purpose |
|---|---|---|
| Strings/enums | StringExtensions, EnumExtensions, StringValueAttribute | formatting and labels |
| Collections | ListExtensions, EnumerableExtensions, MultiPropertyComparer | in-memory selection/sorting |
| Synchronized collections | SynchronizedDictionary, SynchronizedQueue | shared storage, not atomic business workflows |
| Streams/files | StreamExtensions, MemoryStreamExtensions, DirectoryInfoExtensions | data transfer and filesystem helpers |
| Operation results | ResultStatus, ResultStatusT, OpnResult, OpnResultException | historical application contracts |
| Other helpers | HintData, RegexHelper, CompareHelpers, CmdHelper | help text, comparison and console menus |

See the [catalog](EN-Core-API-catalog) for exact namespaces and source declarations. Extension methods may be widely used without explicit references to their declaring class name.
