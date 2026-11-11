# Styles, menus and localization

[Čeština](CS-Formulare-Vzhled-menu-a-lokalizace) · [English](EN-Styles-menus-and-localization) · [Home](Home)

## Style and static assets

```csharp
using KocStack.Web.Bootstrap;
BSEnvironment.SetUpStyle(BSEnvironment.StyleChoice.B5);
```

Choose a style during initialization. The implementation includes B4/B5, floating and DSG variants; BSEnvironment.Config controls CSS classes and layout. Changing the enum does not supply compatible assets by itself.

KcsInclude(false) uses embedded content served by KocStackContentController. The true variant uses a CDN template. Check reachability, application base path and duplicate Bootstrap copies. Historical ASP.NET Framework route setup is not interchangeable with Core hosting.

## Navigation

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

Embed the resource in the selected assembly. If Product belongs to Data while the menu is in Web, select a type from the Web assembly. MainMenu, MainMenuItem and SubMenuItem are programmatic alternatives with their own style assumptions. Filtering menu links improves usability but does not authorize endpoints.

## Localization

UILocalizationXMLAttributes reads field/table names, captions and descriptions. Its properties can change the attribute names. The default shape is:

```xml
<Localization>
  <Item Name="Name" Table="Product" Text="Název" Description="Název produktu" />
  <Item Name="Price" Table="Product" Text="Cena" Description="Cena za jednotku" />
</Localization>
```

Call InitLocalization(assembly, resourceName, append) during startup. A CSV implementation is also available. ResourceTableName/GetResourceTableName affects caption lookup. Localized text should not rename database columns or API fields.
