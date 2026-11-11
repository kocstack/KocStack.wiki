# Auditní hooky a rozšíření historie

[Čeština](CS-Historie-zmen-Hooky-a-rozsireni) · [English](EN-Audit-hooks-and-extensions) · [Home](Home)

## AuditMode

```csharp
[KocStack.Web.EfCoreHistory.AuditMode(
    LogObject = false, LogPropertyChange = true, LogStack = false)]
public partial class Customer { }
```

`LogObject` ukládá celý objekt, `LogPropertyChange` změny hodnot, `LogStack` zásobník. `LogIChangeTrigger` určuje zahrnutí změn z hooků při opětovném zjištění změněných vlastností. `LogHashProperties` obsahuje jména polí oddělená mezerou/čárkou a používá historický MD5 hash; není to šifrování ani obecná náhrada Sensitive. Celý `LogObject` může hodnotu přesto obsahovat, pokud jej nevypnete nebo nezapojíte odpovídající ochranu.

## ISave a IChangeTrigger

```csharp
public sealed class TrackedItem : KocStack.Web.EfCoreHistory.ISave
{
    public long ChangedBy { get; set; }
    public void BeforeSave(long DataUserID) { ChangedBy = DataUserID; }
}
```

`ISave.BeforeSave(long)` je jednoduchý hook entity. `IChangeTrigger.BeforeChangeSave(DbContext, EntityEntry)` navíc dostává context a změnové informace. Hodí se pro technické údaje či záměrnou denormalizaci. Business operaci raději vyjádřete explicitně v Lib, kde je čitelné její pořadí a transakce.

Změny vytvořené uvnitř hooku nejsou rekurzivním spouštěním všech hooků nových entit. Ověřte audit odvozených změn, zejména pokud hook přidává další entity. `AuditChanges=false` a `SkipISave` jsou rozdílné přepínače; vypnutí auditu samo není univerzální vypnutí všech zásahů před uložením.

## Další identifikátory a sloupce

`IExtHistory.ExtHistoryID` umožňuje doplnit druhou vazbu do historie. `IExtendHistoryColumns.GetCustomHistoryColumns(AuditEntry, Dictionary<string,object>)` rozšiřuje seznam měněných sloupců, například pro bitové atributy. Pro doménové ID v samostatném sloupci přepište `InsertAuditEntry(AuditEntry, string)` v potomku `KcsDbContextT<T>` a doplňte model i databázové schéma.

`ResetContextID()` založí nové ID operace uvnitř existujícího contextu. Samotný popis není unikátní identifikátor. U více contextů, které patří k jedné business operaci, předejte společné projektové korelační ID explicitně.

## Komprese a ruční audit

```csharp
KocStack.Web.EfCoreHistory.AuditEntry.UseGZAuditEntry = true;
```

Nastavuje se pro aplikaci. Čtecí část musí umět `GZ:` přes `GZipCompress.DecompressStringUTF8GZ`. Pro ruční opravu nabízí `AuditEntry.CreateUpdateFix(...)` a `SetFixOldNewValue(...)` vytvoření explicitního záznamu; automatický audit je nenahradí u SQL mimo EF.

Neukládejte historii jinam bez vědomého rozhodnutí o transakci, dostupnosti a selhání. Vlastní sink nesmí tiše zahodit historii, kterou aplikace potřebuje. U Sensitive zachovejte bezpečnou serializaci i ve vlastních hookách a exportech.
