# Generated and customized forms

[Čeština](CS-Formulare-Prvni-formular) · [English](EN-Generated-and-customized-forms) · [Home](Home)

FormItems.Create inspects public model properties and field defaults. Set readOnly=false for editing.

```cshtml
@using KocStack.Web.Bootstrap
@model Product
<form method="post" action="@Url.Action("Save")">
    @FormItems.Create(Model, false, null, true,
        new FormItemsOptions { AllowHidePK = true })
    @(new FormActionPanel())
</form>
```

FormActionPanel submits known actions. EFTableController.Save uses that action contract to distinguish saving and deleting. Preserve it if replacing buttons. For antiforgery-protected forms include the token and server-side policy configured by the application.

## Adjust generated fields

```csharp
using KocStack.Web.Bootstrap;
var fields = FormItems.Create(product, false);
fields.OrderFormItems(0, "Name", "Price", "ProductID");
fields.GetItem("ProductID").SetReadOnly();
fields.GetItem("Name").SetCaption("Název produktu");
```

product is the entity instance. Check that an item exists if the definition may omit it. GetTabSelection can partition the same field set across tabs; its selection rules use field names rather than independent models.

FromModel creates a specific FormItem. FormItemDefault or a subclass can override RenderInputField. Controls cover text/textarea, numeric values, dates/times, select/search, flag attributes and time-specific variants. Layout helpers include BSRow, containers, tabs, accordions, panels, buttons and validation summaries.

Prefer standard controls when possible, retaining binding names, encoding and validation. Disabled inputs are normally not submitted, which can affect mass-copy saves. Sensitive properties are omitted from generated forms when supported; custom handwritten HTML does not inherit that behavior automatically. See the [complete custom editor](EN-Custom-field-editor).
