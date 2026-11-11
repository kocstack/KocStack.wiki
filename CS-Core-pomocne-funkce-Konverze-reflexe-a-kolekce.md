# Konverze, reflexe a kolekce

[Čeština](CS-Core-pomocne-funkce-Konverze-reflexe-a-kolekce) · [English](EN-Conversion-reflection-and-collections) · [Home](Home)

## DataRow a typované objekty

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

`TransferItem` je jednoduchý veřejný typ z příkladu serializace. Mapper potřebuje dostupný konstruktor a odpovídající názvy. V nullovatelnosti a konverzi se řiďte výsledným typem, nikoli jen SQL textem.

`ConversionHelper` má převody DB hodnot a varianty s nullable výsledkem. Před zavedením obecného parseru si ověřte jeho reakci na DBNull, prázdný text, neplatné číslo a culture. Nepoužívejte tiše vrácený default tam, kde je neplatný vstup obchodní chybou.

## Reflexe

`Tools.GetProperty`, `GetPropertyValue`, `SetPropertyValue`, `TryGetPropertyValue`, `CopyProperties` a `ReadRow` pomáhají s dynamickými daty. `ReflectionTypeCache` sdílí metadata typů. Pro bezpečnostně důležité vstupy preferujte explicitní seznam povolených vlastností; „zkopírovat všechno primitivní“ může změnit i serverové pole.

Zápis do properties může spustit vlastní setter, čtení getteru může mít vedlejší účinek. Pro diagnostiku citlivých objektů používejte Sensitive snapshot místo univerzálního reflexního dumpu.

## Další rodiny

| Oblast | Třídy / soubory | Praktické použití |
|---|---|---|
| Řetězce a enumy | StringExtensions, EnumExtensions, StringValueAttribute | Formátování a popisky; záleží na konkrétním namespace |
| Kolekce | ListExtensions, EnumerableExtensions, MultiPropertyComparer | Výběr a řazení v paměti |
| Synchronizované kolekce | SynchronizedDictionary, SynchronizedQueue | Sdílené kolekce, nikoli automatická atomická business operace |
| Streamy a soubory | StreamExtensions, MemoryStreamExtensions, DirectoryInfoExtensions | Přenos a čtení dat, s vlastním uvolňováním prostředků |
| Výsledek operace | ResultStatus, ResultStatusT, OpnResult, OpnResultException | Historické aplikační kontrakty; sjednoťte s cílovým projektem |
| Pomocná data | HintData, RegexHelper, CompareHelpers, CmdHelper | Nápověda, porovnání a konzolové nabídky |

Úplný seznam souborů, namespace a veřejných deklarací je v [referenci Core](CS-Reference-Core). Extension třídy se běžně nevolají jménem, proto absence přímé reference na typ neznamená, že se nepoužívají.
