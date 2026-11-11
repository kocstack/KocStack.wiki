# Rozšíření controlleru a validace

[Čeština](CS-Controllery-Rozsireni-a-validace) · [English](EN-Controller-extensions-and-validation) · [Home](Home)

Zachovejte standardní CRUD a přepište nejmenší potřebný rozšiřovací bod. V projektech s generovanými controllery patří změny do samostatného partial souboru.

| Metoda / vlastnost | Kdy ji upravit |
|---|---|
| `TableName`, `GetTableNameSelect()` | Jiný SQL zdroj seznamu |
| `PrimaryKey` | Odlišná konvence klíče |
| `GetGridDefinition()` | Sloupce, filtry a výstup |
| `GetFixedWherePart()` | Povinné omezení seznamu |
| `GetWherePart(GridColumn,string)` | Vlastní filtr |
| `GetDataTable(string)`, `GetRowCount(string)` | Úprava dat a odpovídajícího countu |
| `DataAdd()`, `DataItem(long)`, `FindItem(DbContext,long)` | Výchozí hodnoty a načtení |
| `BeforeSaveItem(bool,T,T)` | Kontrola nebo doplnění před uložením |
| `Save_SaveItem_Data(DbContext,T,bool,bool)` | Složitější společné uložení |
| `Save_DeleteItemData(...)` | Pravidla mazání |
| `CopyData_IgnoreProperty(PropertyInfo)` | Zamezení hromadnému přepsání vybraných vlastností |

## Validace jedné entity

Následující metody patří do `ProductController : EFTableController<Product>` z rychlého startu:

```csharp
protected override void BeforeSaveItem(bool isNew, Product dbItem, Product postSaveItem)
{
    if (dbItem.Price < 0)
        throw new InvalidOperationException("Cena nesmí být záporná.");
    base.BeforeSaveItem(isNew, dbItem, postSaveItem);
}
```

Pro polní validaci definujte DataAnnotations a používejte projektový kontrakt `DataState`/ModelState s `BLValidationException`. Neukazujte konečnému uživateli technické výjimky s SQL nebo interním stackem. Příklad výše ukazuje místo kontroly, nikoli finální lokalizovaný chybový kontrakt aplikace.

## Více změn v jedné transakci

Přepsaná `Save_SaveItem_Data(T)` může vytvořit jeden context, zahájit transakci a zavolat `base.Save_SaveItem_Data(dc, model, false)`. Potom doplní související entity, jednou zavolá `dc.SaveChanges()` a potvrdí transakci. Při výjimce musí transakce skončit rollbackem. Nekombinujte několik contextů a přímé SQL s očekáváním automatického společného commitu.

## Oprávnění a seznam

Povinné omezení dat aplikujte na data i count a odpovídající detail, zápis a mazání. Pouhé filtrování UI nebo `GetFixedWherePart` nebrání přístupu k cizímu `Item/{id}`. Pokud projekt mění SQL pomocí ACL, zachovejte parametrizaci a otestujte všechny cesty. Pole, která smí měnit jen server, vyjměte z kopírování nebo použijte explicitní vstupní DTO a vlastní operaci.
