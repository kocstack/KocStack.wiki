# Vzhled, menu a lokalizace

[Čeština](CS-Formulare-Vzhled-menu-a-lokalizace) · [English](EN-Styles-menus-and-localization) · [Home](Home)

## Vzhled a statické soubory

```csharp
using KocStack.Web.Bootstrap;
BSEnvironment.SetUpStyle(BSEnvironment.StyleChoice.B5);
```

Styl zvolte při startu, před vykreslováním. Implementace obsahuje B4/B5, floating a DSG varianty; `BSEnvironment.Config` určuje CSS třídy a rozložení. Změna enumu sama nedodá kompatibilní CSS/JS do layoutu.

`KcsInclude(false)` odkazuje na lokální embedded obsah přes `KocStackContentController`. `KcsInclude(true)` používá CDN šablonu. Zkontrolujte síťovou dostupnost, base path aplikace a nekombinujte dvě verze Bootstrapu. Historický ASP.NET Framework potřebuje vlastní registraci rout a konfiguraci; nepřenášejte ji beze změny do Core.

## Menu

`MenuHeader.GetNavMenuItemsXml(assembly, resourceName)` načte XML resource. Příklad odpovídající polím `MenuItemLinks`:

```xml
<menu>
  <item type="LINK" text="Domů" href="~/" />
  <item type="DROPDOWN" text="Administrace" href="#" />
  <item type="DROPDOWNITEM" text="Produkty" href="~/Demo/Product" />
</menu>
```

```cshtml
@using KocStack.Web.Bootstrap
@(new MenuHeader(
    MenuHeader.GetNavMenuItemsXml(typeof(Product).Assembly, "MenuItems.xml"),
    new LogoControl("Demo", "")))
```

Resource musí být ve zvolené assembly jako EmbeddedResource. Pokud je Product v datové assembly a menu ve webové, použijte místo Product typ z webové assembly. Programové alternativy jsou `MainMenu`, `MainMenuItem` a `SubMenuItem`; historické renderery mohou mít vlastní Bootstrap předpoklady.

Menu filtrujte podle práv kvůli použitelnosti, ale endpoint musí být chráněný samostatně. Skrytí odkazu není autorizace.

## Lokalizace

`UILocalizationXMLAttributes` čte položky s názvem, tabulkou, textem a popisem. Konkrétní názvy XML atributů lze změnit jeho vlastnostmi. Standardní tvar:

```xml
<Localization>
  <Item Name="Name" Table="Product" Text="Název" Description="Název produktu" />
  <Item Name="Price" Table="Product" Text="Cena" Description="Cena za jednotku" />
</Localization>
```

Zapojení: `UILocalizationXMLAttributes.InitLocalization(assembly, resourceName, append)`. Existuje i CSV implementace. Pro dohledání popisku je důležité `ResourceTableName`/`GetResourceTableName()` controlleru. Zdroj načtěte při startu a ověřte shodu názvů; překlad nemá měnit jména polí v API ani databázi.
