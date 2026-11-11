# Číselníky a společná pravidla polí

[Čeština](CS-Formulare-Ciselniky-a-vychozi-nastaveni) · [English](EN-Lookups-and-shared-field-defaults) · [Home](Home)

Výchozí nastavení registrujte při inicializaci. Umožní, aby se stejně pojmenované pole chovalo konzistentně v gridech a formulářích.

```csharp
using KocStack.Web.Bootstrap;
FormItem.SetAsTextArea("Description");
FormItem.SetAsTimeOnly("starttime");
FormItem.SetDefaultCombo("CategoryID",
    "select CategoryID, Name from dbo.Category", false);
```

Třetí argument `SetDefaultCombo` je **`asSearch`**, nikoli volba cache. Pro skutečné vyhledávání musí SQL odpovídat parametrickému kontraktu SearchListSource; velký seznam nenahradíte pouze změnou vzhledu comboboxu. `SetAsTimeOnly` je podmíněno moderním cílem, časové typy a datum/čas testujte s providerem.

## Podrobná konfigurace

```csharp
using KocStack.Web.Bootstrap;
using KocStack.Web.Mvc;
var defaults = new FormItemDefault
{
    ColumnName = "CategoryID",
    Title = "Kategorie",
    AllowEmptyValue = false,
    WebInputType = KocStack.Web.WebInputType.ComboBox,
    SelectListSource = new SelectListSourceDB
    {
        db = KocStack.Data.DefaultDb.defaultDB,
        Name = "demo:categories",
        Sql = "select CategoryID, Name from dbo.Category"
    }
};
FormItem.SetItemDefaults(defaults);
```

Zdroj vrací ID a text. Jejich skutečné pořadí a názvy přizpůsobte použité implementaci zdroje. Pro konkrétní tabulku lze nastavení rozlišit kombinací názvu sloupce a tabulky; `GetDefaultsKey` ukazuje přesný klíč.

`SearchListSourceDB` používá parametr standardně `xlike` a volbu `CreateLikeFromValue`. `SelectListCached` a `SearchListCached` obalují zdroj; obecná [cache](CS-Konfigurace-Cache) má vlastní interval. Nezavádějte globální cache přes uživatelsky omezené seznamy bez zahrnutí oprávnění do klíče.

## Enumy, bitmapy a výchozí editory

`InitAttributes<T>` nastavuje atributový editor pro typ enumu, typicky nad sloupcem `attributes`. Rozlišujte enum s jednou hodnotou a `[Flags]` bitmapu. `SetDefaultWebInputType(Type, WebInputType, bool?)` nastaví editor podle CLR typu. `SetItemDefaults` je pro pravidla konkrétního sloupce; aplikujte je před generováním první definice.

Při špatném popisku ověřte lokalizaci, sloupcový default, formátovací pravidlo a zdroj číselníku odděleně. Ukládání neexistujícího ID musí zamítnout server nebo DB vazba, ne jen combo.
