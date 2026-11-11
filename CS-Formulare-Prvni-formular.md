# Automatický i upravený formulář

[Čeština](CS-Formulare-Prvni-formular) · [English](EN-Generated-and-customized-forms) · [Home](Home)

`FormItems.Create(model, readOnly, ...)` vytvoří sadu polí podle veřejných vlastností a výchozích pravidel. Pro editaci nastavte `readOnly=false`.

```cshtml
@using KocStack.Web.Bootstrap
@model Product
<form method="post" action="@Url.Action("Save")">
    @FormItems.Create(Model, false, null, true,
        new FormItemsOptions { AllowHidePK = true })
    @(new FormActionPanel())
</form>
```

`FormActionPanel` posílá známou akci; `EFTableController.Save` podle ní rozlišuje uložení a mazání. Pokud nahradíte tlačítka vlastním HTML, zachovejte jeho akční kontrakt. U formuláře chráněného antiforgery vložte token a odpovídající serverovou kontrolu podle hostitele.

## Úprava sady polí

```csharp
using KocStack.Web.Bootstrap;
var fields = FormItems.Create(product, false);
fields.OrderFormItems(0, "Name", "Price", "ProductID");
fields.GetItem("ProductID").SetReadOnly();
fields.GetItem("Name").SetCaption("Název produktu");
```

`product` je instance entity. Přítomnost položky nejprve ověřte, pokud definice může některé vlastnosti vynechat. `GetTabSelection` pomáhá rozdělit sadu mezi záložky; pravidla výběru pracují s názvy polí, nejde o nezávislý model.

## Jednotlivé prvky

`FormItem.FromModel` vytvoří položku pro konkrétní vlastnost a WebInputType. `FormItemDefault` nebo vlastní potomek umožňuje přepsat `RenderInputField`. K dispozici jsou text, textarea, numerický vstup, datum/čas, select/search, atributové bitmapy a časové varianty. Obalové prvky zahrnují `BSRow`, `ContainerControl`, `TabsBuilder`, `AccordionBuilder`, `FormCustomPanel`, tlačítka a validační souhrn.

Vyhněte se ručnímu skládání názvů a hodnot polí, pokud stejnou věc řeší standardní prvek. Dodržte názvy pro model binding, escapování, read-only/disabled chování a serverovou validaci. `disabled` pole se běžně neposílá, což může při hromadném kopírování ovlivnit uložení.

Pro Sensitive je automatický formulář speciální: označené vlastnosti se nevykreslují. Vlastní ručně napsaný editor nebo HTML tuto ochranu automaticky nedědí.
