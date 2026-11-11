# EF modely a generování

[Čeština](CS-Databaze-EF-a-generovani) · [English](EN-EF-models-and-generation) · [Home](Home)

Výchozí způsob práce v aplikacích je database-first. Databázový model je zdroj struktury, generátor vytvoří EF entity a mapování. Vlastní rozšíření žijí mimo generované soubory.

## Postup změny

1. Změňte schválený DB model a ověřte kompatibilitu staré aplikace s novou DB.
2. Generujte z určené strukturální databáze, nikoli nahodile z lokálního devu.
3. Projděte diff modelů, názvy klíčů, nullability, vazby, precision a dědičnost.
4. Zachovejte partial soubory a auditovaný základ contextu.
5. Sestavte aplikaci a ověřte čtení, zápis, historii a API nad změněnou entitou.

Samostatný generátor může zajistit integraci EF Core Power Tools, konfiguraci, dry-run a atributy modelu. KocStack poskytuje runtime, nikoli celý generátor.

## Partial rozšíření

```csharp
using System.ComponentModel.DataAnnotations.Schema;
public partial class Customer
{
    [NotMapped]
    public string DisplayName => $"{FirstName} {LastName}".Trim();
}
```

Příklad předpokládá generovanou partial entitu `Customer` s vlastnostmi `FirstName`, `LastName`. Nikdy nepřidávejte tento soubor do složky, kterou generátor přepisuje.

Context vytvářejte pro jednu práci a uvolněte. Pro uživatelskou operaci nastavte správné `DataUserID`, popis a kontext auditu; context získaný z projektového základu controlleru může nést více informací než obecná továrna.

`LocalTimeUtils`, `LocalTimeFixEnum` a `FixLocalTime` řeší některé konverze datum/čas. Vyjasněte, zda DB ukládá UTC, lokální čas či datum bez zóny, a ověřte serializaci. Zkopírování historického `Npgsql.EnableLegacyTimestampBehavior` není univerzální oprava modelu času.
