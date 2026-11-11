# Lookups and shared field defaults

[Čeština](CS-Formulare-Ciselniky-a-vychozi-nastaveni) · [English](EN-Lookups-and-shared-field-defaults) · [Home](Home)

Register field defaults during startup so the same field behaves consistently in grids and forms.

```csharp
using KocStack.Web.Bootstrap;
FormItem.SetAsTextArea("Description");
FormItem.SetAsTimeOnly("starttime");
FormItem.SetDefaultCombo("CategoryID",
    "select CategoryID, Name from dbo.Category", false);
```

The third SetDefaultCombo argument is **asSearch**, not a cache toggle. Search SQL must follow the SearchListSource parameter contract. A large list does not become an efficient search merely by changing its appearance. SetAsTimeOnly depends on the target framework; verify time values with the provider.

## Detailed definition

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

The source provides an ID and display text. Match the expected order/names of the concrete source. Defaults can be qualified by column and table; GetDefaultsKey defines the exact key.

SearchListSourceDB normally uses xlike and CreateLikeFromValue. SelectListCached and SearchListCached wrap a source; the general cache has its own refresh policy. Do not globally cache user-restricted choices without including visibility in the key.

InitAttributes<T> configures a flags editor. Distinguish a single enum value from a Flags bitmap. SetDefaultWebInputType selects a control by CLR type, while SetItemDefaults targets a particular field. Apply defaults before generating the first form/definition. Validate submitted lookup IDs on the server or through constraints; a combo is not data access enforcement.
